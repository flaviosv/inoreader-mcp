Status: Draft

# Inoreader MCP server

| | |
|---|---|
| **Status** | confirmed by the owner (only user), 2026-12-18, in the build request |
| **Ready to plan?** | 3 slices: `list_unread` clear with defaults taken, `mark_read` clear, `list_articles` clear with defaults taken |
| **Blocks go-live** | the two deployment checks and the owner actions listed in Open |
| **Review** | 2027-01-15 - the owner |

**How to read.** From Summary to Open is the design. Slices cuts the work: one section per slice, with its rules, its contract and the data that matters. The spec of each slice details the rest against the code.

## Summary

Claude cannot reach Inoreader today. This builds a remote MCP server in Go, added to Claude as a custom connector, that lets a daily digest agent list unread articles of one tag and mark them as read, plus a few reading and tagging tools. It deliberately cannot unsubscribe feeds or delete tags.

1. A stateless Go server on Vercel, speaking MCP over Streamable HTTP.
2. One long secret in the URL path is the only access control.
3. The rotating Inoreader token lives in Upstash Redis and is refreshed under a lock.
4. No tool destroys anything in Inoreader.

**What is expensive to get wrong:** losing the refresh token. Recovery means authorizing the Inoreader app again in a browser.

## Context and problem

**Where the project is.** Not shipped: the repository has no server code yet.

**Who cannot do this.** The owner wants a daily digest agent to read the unread articles of the tag `Duet` and mark them as read afterwards. Claude has no access to Inoreader, so neither step can be automated.

**Constraints given.** Go. Deployed to the owner's Vercel account. A fixed key for MCP authentication. A public repository that never holds a key. Upstash Redis is the one added service, accepted by the owner on 2026-12-18.

**What this reuses.** The deploy pattern of the owner's other Vercel app: a GitHub Actions workflow on push to `main`.

## How we will know it worked

| What to watch | Target | How to measure |
|---|---|---|
| Digest runs that list and mark `Duet` with nobody touching the server | 7 consecutive days by 2027-01-15 | the digest agent's output of each day |
| Daily Inoreader quota used by the digest | under 20 of 100 requests in each zone | the usage values returned in each tool result |

**Signs it is going wrong:**

1. A tool call fails with an authorization error from Inoreader.
2. A tool call fails with the daily limit reached.

## Scope

**In**

1. The three tools of the request: `list_unread`, `mark_read`, `mark_all_read`.
2. Extra reading tools: `list_tags`, `list_subscriptions`, `list_articles`, `get_articles`.
3. Extra writing tools: `edit_tags`, `subscribe`.
4. Automated deployment from `main`.

**Out**

| Left out | Why / where it lands |
|---|---|
| Unsubscribe a feed, delete or rename a tag | destructive and not needed by the digest; done in Inoreader itself |
| Authorizing the Inoreader app from the server | the owner already holds tokens |
| More than one user | personal server |

**Unchanged** (so nobody hunts): the owner's other app and its database.

## How it works

### Overview

```mermaid
flowchart LR
  C[Claude connector] -->|"HTTPS /SECRET/mcp"| S[Go server on Vercel]
  S -->|read and rotate token| R[(Upstash Redis)]
  S -->|Bearer token| I[Inoreader API]
```

1. Claude calls a tool through the secret URL.
2. The server reads the token from Redis and refreshes it when it is close to expiring.
3. The server calls Inoreader and returns the result with the quota used.

### Data model

| Record | Role | New? | Detail in |
|---|---|---|---|
| `inoreader:token` | the single current token pair and its expiry | new | [list_unread](#list_unread) |

### Heavier alternative

The server implements OAuth for Claude and its own Inoreader authorization screen.

- **Why not now:** there is one user, who asked for a fixed key.
- **When it wins:** other people use the server.
- **What this design does not survive:** a second Inoreader account, which the single token record cannot hold.

## Key decisions

These are hard to reverse; slices cite them by code.

| | Decision | Slices it affects |
|---|---|---|
| D1 | Secret path access | list_unread, mark_read, list_articles |
| D2 | One token, one refresher | list_unread |
| D3 | Bounded mark-all | mark_read |
| D4 | No destructive tools | mark_read, list_articles |
| D5 | Nothing secret in the repository or logs | list_unread, mark_read, list_articles |

### D1 — Secret path access

**Rule.** Only `/<SECRET>/mcp` answers. A wrong or missing secret, and every other path, gets 404. A server without a configured secret answers 404 to everything.

**Consequence.** The connector URL is a password. Rotating it means changing the environment variable, redeploying and adding the connector again.

**Careful.** Vercel records each request path in the owner's runtime logs, kept 1 hour on the Hobby plan. The server cannot prevent that.

**Alternative.** A key in a request header keeps it out of those logs. It wins once Claude's request-header option, a limited beta, is available to the owner.

### D2 — One token, one refresher

**Rule.** Inoreader returns a new refresh token on every refresh (observed 2026-12-18). The new pair is saved before it is used, and two simultaneous calls never refresh twice.

**Consequence.** A refresh that succeeds and is not saved loses access until the app is authorized again. Without a reachable store there is no refresh.

**Careful.** A free Upstash database with no requests for about 30 days is deleted, with a backup kept. A digest that stops that long needs the token restored.

**Alternative.** A table in the owner's existing database adds no service. It was set aside because the public server would then need a restricted login into another app's database.

### D3 — Bounded mark-all

**Rule.** `mark_all_read` requires the `fetched_at` returned by `list_unread` and marks only items older than it. `fetched_at` is taken before Inoreader is asked.

**Consequence.** Items that arrive later stay unread. The caller uses the `fetched_at` of the first page, and marks all only after reading every page, or unseen older items are marked too.

### D4 — No destructive tools

**Rule.** No tool unsubscribes a feed or deletes or renames a tag.

### D5 — Nothing secret in the repository or logs

**Rule.** Keys, tokens, the path secret and the Redis credentials live only in environment variables, the token record and a git-ignored local file. The server never writes them, or a request path, to its logs or error messages.

## Open

What needs somebody to act or verify before release.

| Item | Where it stands | Blocks | Where |
|---|---|---|---|
| Claude connects to a Go server behind Vercel, including the SDK's host check | not verified, checked on the first deployment | go-live of list_unread | [list_unread](#list_unread) |
| Full article content request (`stream/items/contents`) | not verified: listed by Inoreader's rate-limit page, with no page of its own | go-live of list_articles | [list_articles](#list_articles) |
| Accept Upstash's terms in the Vercel Marketplace | pending with the owner | go-live of list_unread | [list_unread](#list_unread) |
| Keep or drop the empty schema `inoreader` created earlier in the existing database | pending with the owner | go-live of list_unread (cleanup only) | [list_unread](#list_unread) |
| `VERCEL_TOKEN` secret in the GitHub repository | pending with the owner | go-live of list_unread (automated deploy only) | [list_unread](#list_unread) |
| Add the connector in Claude | pending with the owner | go-live of list_unread | [list_unread](#list_unread) |

## Slices

| Slice | Delivers | Status |
|---|---|---|
| [list_unread](#list_unread) | a deployed server Claude can connect to that lists unread articles of a tag | clear — 2 defaults taken |
| [mark_read](#mark_read) | the digest can mark what it read | clear |
| [list_articles](#list_articles) | browsing, full content, tagging and subscribing | clear — 1 defaults taken |

**Order:** list_unread → mark_read → list_articles. Nothing runs in parallel: each slice builds on the merged one before it.

**Left to the spec:** input validation, error messages, how summaries are turned into plain text.

---

### list_unread

> **Delivers:** a deployed server that answers `list_unread` through the secret URL.
> **Status:** clear — 2 defaults taken · **Applies:** D1 (Secret path access), D2 (One token, one refresher), D5 (Nothing secret in the repository or logs) · **Depends on:** nothing

**Behaviour**

| Situation | What happens | Response |
|---|---|---|
| Wrong or missing secret | nothing is read | 404 |
| Token still valid | the stored token is used | the items |
| Token expired or close to it, or Inoreader rejects it | one refresh, saved, then the call runs | the items |
| Token store unreachable | no refresh is attempted | tool error naming the store |
| Refresh is refused | stored token unchanged | tool error saying the app must be authorized again |
| Daily limit reached | nothing is retried | tool error naming the limit and when it resets |

**Contract**

1. `POST /<SECRET>/mcp` MCP Streamable HTTP, stateless, consumed by Claude.
2. `list_unread(tag = "Duet", n = 100, continuation?)` → `items[]` of `id`, `title`, `source`, `published`, `summary` (plain text, about 300 characters), `original_url`, `inoreader_url`; plus `fetched_at`, `continuation` when there are more, and the Zone 1 and Zone 2 usage. `n` is at most 100.

**Data**

New record `inoreader:token` in Redis, empty until the first deployment.

| Field or constraint | What it means |
|---|---|
| one fixed key | there is exactly one current token |
| `expires_at` | when the access token stops working |

**Flow**

```mermaid
sequenceDiagram
  participant C as Claude
  participant S as Server
  participant R as Redis
  participant I as Inoreader
  C->>S: list_unread
  S->>R: read token
  alt close to expiry
    S->>R: take the expiring lock and read again
    alt still close to expiry
      S->>I: refresh
      alt refused
        I-->>S: error
        S-->>C: tool error, authorize again
      else
        I-->>S: new pair
        S->>R: save pair and release lock
      end
    end
  end
  S->>I: stream contents
  I-->>S: items and quota
  S-->>C: items, fetched_at, quota
```

**Alternatives considered**

1. Deploying only by hand from the command line: wins if the owner does not want a Vercel token stored in GitHub.

**Open — defaults taken**

1. How deployment happens. **Default: a GitHub Actions workflow on push to `main`, plus one manual deployment to verify this slice.** It copies the owner's other app.
2. How the first token pair gets into Redis. **Default: a one-off command that reads the local ignored file.** The same command restores access after a new authorization.

---

### mark_read

> **Delivers:** `mark_read` and `mark_all_read`.
> **Status:** clear · **Applies:** D1 (Secret path access), D3 (Bounded mark-all), D4 (No destructive tools), D5 (Nothing secret in the repository or logs) · **Depends on:** list_unread

**Behaviour**

| Situation | What happens | Response |
|---|---|---|
| Ids from `list_unread` | those items become read | count and quota |
| `mark_all_read` without `ts` | nothing is marked | tool error |
| Items arrived after `fetched_at` | they stay unread | quota |
| Daily Zone 2 limit reached | nothing is retried | tool error naming the limit |

**Contract**

1. `mark_read(ids)` → number marked and quota; at most 100 ids.
2. `mark_all_read(tag = "Duet", ts)` → quota.

Testing never runs either tool against the owner's account without the owner asking.

---

### list_articles

> **Delivers:** `list_tags`, `list_subscriptions`, `list_articles`, `get_articles`, `edit_tags` and `subscribe`.
> **Status:** clear — 1 defaults taken · **Applies:** D1 (Secret path access), D4 (No destructive tools), D5 (Nothing secret in the repository or logs) · **Depends on:** list_unread, mark_read

**Behaviour**

| Situation | What happens | Response |
|---|---|---|
| The digest needs more than the short summary | full text of the chosen articles is fetched | plain text and quota |
| Star, label or unmark articles | only the named tags change | quota |
| Mark as unread several old articles at once | Inoreader keeps those older than 30 days read | quota |
| Subscribe to a feed already followed | Inoreader reports it as added | the feed |

**Contract**

1. `list_tags()` → folders and tags with unread counts.
2. `list_subscriptions()` → feeds with their folders.
3. `list_articles(stream, unread_only = false, n, continuation?)` → the item shape of `list_unread`; `stream` is a tag, a folder, a feed or the starred list.
4. `get_articles(ids)` → the items with their full text.
5. `edit_tags(ids, add, remove)` → quota.
6. `subscribe(url)` → the added feed.

**Open — defaults taken**

1. Which extra tools. **Default: the six above.** The owner allowed more operations than requested; these help a digest and none destroys anything.

## References

1. [Inoreader developer docs](https://www.inoreader.com/developers/), read 2026-12-18: endpoints, OAuth refresh, rate limits, `ts` in seconds or microseconds.
2. [Vercel Go runtime](https://vercel.com/docs/functions/runtimes/go), read 2026-12-18: a root `go.mod` and `main.go` listening on `PORT`.
3. [Vercel runtime logs](https://vercel.com/docs/logs/runtime), read 2026-12-18: request path recorded, retention by plan.
4. [Official MCP Go SDK](https://pkg.go.dev/github.com/modelcontextprotocol/go-sdk/mcp), read 2026-12-18: stateless mode and host protection; v1.9.1 is current.
5. [Upstash Redis FAQ](https://upstash.com/docs/redis/help/faq), read 2026-12-18: inactive free databases are deleted after about 30 days, with a backup.
6. [Claude custom connectors](https://claude.com/docs/connectors/custom), from a search summary on 2026-12-18, page not read: request headers are a limited beta.
