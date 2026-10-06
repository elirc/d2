# 02-review-checklists.md

Each section pairs a review question with what this codebase does today, with a `file:line` you can open. Items marked **open** are defects or risks in the current code - use them to calibrate your own reviews. Verified against the source on 2026-10-06.

## Review creation (`src/app/api/reviews/route.ts`)

- **Is input validated before any write?** Yes: `reviewSourceSchema.safeParse` (line 40) and the project lookup (45-51) both return before the insert at line 75.
- **Do multi-step writes share a transaction?** **Open:** no. Insert review (75), write rules (95-113), update metadata (128-131) are separate. A failure after line 75 leaves a `pending` review.
- **Do storage and response agree?** Yes since the course fix: both use `reviewMetadata` (122-136). See `astraupskill/`.
- **Does a missing optional reference fail loudly?** **Open:** an unknown `promptTemplateId` silently yields `template: undefined` (65-73, 115-116).
- **Do filters mean what they say?** **Open:** in `GET`, `from` filters `createdAt` but `to` filters `completedAt` (16-17), so `?to=` silently drops every pending or failed review (their `completedAt` is null). No pagination either (19-29).
- **Is the same thing validated twice?** `rules` is validated by `reviewSourceSchema` (`src/lib/validation/schemas.ts:57`) and again at line 95; the second `safeParse` can never fail in production.

## Streaming (`src/app/api/reviews/[id]/stream/route.ts`, `src/lib/review/anthropic-review.ts`)

- **Does the consumer use the stored snapshot?** **Open:** no - it re-reads the active template and current rules (stream route 23-28) and ignores `sourceMetadata.template` / `.rules`. A review created with `promptTemplateId` runs with the wrong prompt.
- **Is the run at-most-once?** **Open:** no status guard; every GET re-runs the review. `anthropic-review.ts:71` sets `running` unconditionally and each finding gets a fresh UUID (line 133), so an `EventSource` auto-reconnect duplicates findings and cost.
- **Are tool calls deduplicated deterministically?** Mostly, via `handledToolCalls`; but the fallback key includes `Math.random()` (`anthropic-review.ts:154`), so a call without id or index can never be recognised as already handled.
- **Is every failure terminal?** On a thrown error the review is set to `error` and the error rethrown (`anthropic-review.ts:265-268`); the route turns it into an SSE `error` event with the raw `error.message` (stream route 87-88). Malformed tool payloads are dropped silently (`handleToolPayload` returns `null`).
- **Is cost tracked honestly?** Token counts and an estimated cost are stored, with hardcoded per-token coefficients (`anthropic-review.ts:261`).

## Sharing and secrets

- **Who can read share-link secrets?** **Open:** `GET /api/reviews/[id]` includes `shareLinks: true` (`src/app/api/reviews/[id]/route.ts:25`) - every link's slug and `passwordHash` - with no authentication.
- **How are passwords stored and compared?** **Open:** unsalted SHA-256 (`src/app/api/reviews/[id]/share/route.ts:10-12`), compared with `!==` (`src/app/api/reviews/share/[token]/route.ts:29`), and sent as `?password=` (line 15), which ends up in logs.
- **What does a shared link reveal?** The whole review row (`share/[token]/route.ts:34-52`), including `unifiedDiff` and `sourceMetadata` with any `projectContext` file contents, not just findings.
- **Is expiry enforced?** Yes, 410 after `expiresAt` (`share/[token]/route.ts:24-26`).

## GitHub integration (`src/app/api/github/post-review/route.ts`)

- **Is the payload validated?** Only for presence (lines 21-25), via a type cast rather than Zod.
- **What happens on partial failure?** **Open:** comments are posted one by one in a loop (47-56); a failure mid-loop leaves some comments posted and returns a 500, and a retry posts the first ones again.
- **Where does the token come from?** The request body (`githubToken`). It is not stored, but anyone who can call the route can make the server post with any token they supply.

## Data and persistence

- **Can the database client leak connections?** `src/lib/db/client.ts:14-16` creates a new `Pool` on every module evaluation; only the Drizzle wrapper is cached on `globalThis` (18-22). In dev hot reload, each reload creates a pool that is never used or closed.
- **Are defaults consistent?** `POST /api/projects` always inserts a rules row and an active template (`src/app/api/projects/route.ts:37-53`), so the "no rules row" branch in review creation only occurs for projects created some other way.

## Authorization

- **Is any route authenticated?** **Open:** no. `grep -rli "session" src` finds nothing; every route is public. Review ids are UUIDs, which makes them hard to guess but not secret once shared.

## Tests

- **What is covered?** One file, six cases, all on `POST /api/reviews` with stubbed dependencies (`tests/runtime-review-metadata.test.mjs`). Run with `node --experimental-vm-modules --test tests/runtime-review-metadata.test.mjs`; there is no `npm test` script.
- **What is not?** The diff parser (`src/lib/diff/parse.ts`, 295 lines), `PartialJsonAccumulator`, the stream route, share/export routes, and real Zod/Drizzle behaviour. `PartialJsonAccumulator` (`src/lib/streaming/partial-json.ts`) and `parse.ts` are pure functions and are the cheapest next tests to write.
