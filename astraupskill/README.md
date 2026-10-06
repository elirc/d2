# D2 review metadata CRUD upskill

D2 is a Next.js 14 AI code-review assistant: a user submits a diff, code, files or a GitHub PR URL, the app stores a `reviews` row, and a Server-Sent Events route streams Anthropic tool-use findings back into the UI and into PostgreSQL (Drizzle ORM).

This course is about one bug fix in the review POST route and the habits it teaches. A submitted `rules` object is persisted (update or insert) as the project's current rules *before* the review's `sourceMetadata` is written, and the response is built from that same final value. The route is [src/app/api/reviews/route.ts](../src/app/api/reviews/route.ts); the pre-fix route is preserved byte-for-byte in [snapshots/reviews-route.ts.original.txt](snapshots/reviews-route.ts.original.txt).

## What you will run

One test file, no install needed:

```bash
node --experimental-vm-modules --test tests/runtime-review-metadata.test.mjs
```

It needs Node >= 22.13 (the loader imports `stripTypeScriptTypes` from `node:module`). There is no `npm test` script in `package.json`; use the command above. Expected output: `# tests 6`, `# pass 6`. Re-run on 2026-10-06 with Node 22.16.0: 6/6 passed in a fresh clone with no `node_modules`.

The test loads the **real** route source through `tests/helpers/load-typescript.mjs` and stubs only its imports (Drizzle, `next/server`, the DB client and schema, the validation schemas, ingestion). It proves call order, written metadata, response JSON, and error identity. It is not a live database, Next server, authentication, or transaction test.

## Chapters

| Chapter | What it is for | Budget |
|---|---|---|
| [01 codebase map](01-CODEBASE-MAP.md) | The POST route line by line, then where its output goes | 30 min |
| [02 concepts](02-CONCEPTS.md) | Snapshots vs mutable config, consistency vs atomicity, double validation | 30 min |
| [03 worked change](03-WORKED-CHANGE.md) | The actual diff against the snapshot, and why each line matters | 30 min |
| [04 testing and debugging](04-TESTING-AND-DEBUGGING.md) | How the VM loader works, how to add a case, a failure lab | 45 min |
| [05 practice](05-PRACTICE.md) | Nine exercises with runnable checks, easy to hard | 2-3 h |
| [06 solutions](06-SOLUTIONS-AND-REVIEW.md) | Model answers and a review rubric | 30 min |
| [07 trace lab](07-TRACE-LAB.md) | Six POST paths, then the stream route that consumes the review | 30 min |
| [VERIFICATION](VERIFICATION.md) | What was run, when, and what it does not prove | 10 min |

## The one thing to keep in mind

The fix makes the stored snapshot and the response agree. It does **not** make the stream route use that snapshot: `GET /api/reviews/[id]/stream` re-reads the project's *current* rules and *active* template (`src/app/api/reviews/[id]/stream/route.ts:23-28`) when it calls the model. Chapter 02 and exercise 7 work through what that means. Review and rules writes are also still separate statements with no transaction; the course names that limit rather than claiming rollback or idempotency.
