# Verification and limits

## What was executed

The original delivery ran `tests/runtime-review-metadata.test.mjs` against the real `src/app/api/reviews/route.ts` through the dependency-free VM loader in `tests/helpers/load-typescript.mjs`. The command record is [evidence/results.json](evidence/results.json): `node --experimental-vm-modules --test tests/runtime-review-metadata.test.mjs`, exit code 0, 6 tests, recorded 2026-09-22. The record names a log file (`crud-b03-astra-runtime.log`) that was not committed to this repository; only the JSON record is present.

Six cases passed:

1. submitted rules update the existing project rules and appear in both stored metadata and response;
2. submitted rules create a missing rules row;
3. omitted rules retain the existing snapshot without a rules write;
4. no rules anywhere leaves the `rules` property absent;
5. a rules persistence error escapes before the metadata update and before any success response;
6. a missing project (404) and an invalid source (400) return early with zero writes.

## Re-run (2026-10-06, documentation pass)

In a fresh clone with no `node_modules`, Node 22.16.0: `# tests 6 / # pass 6 / # fail 0`. The same session also ran:

- both failure-lab mutations from chapter 04 (4 failures and 2 failures respectively), restoring `route.ts` afterwards (`git status` clean);
- the four extra cases from exercises 3-6 in a scratch copy of the test file with the two fixture options described there: 10/10 passed.

Every `file:line` cite in chapters 01-07 was checked against the source in that clone.

## What this does not prove

The test uses explicit doubles for Drizzle queries and writes, both Zod schemas (always succeed unless `invalid` is set), ingestion, and `NextResponse`. It does not execute a real database, real Zod validation, the Next request pipeline, authentication, browser HTTP, or the stream route. It does not prove a transaction: review and rules writes remain separate statements, and a failure after the review insert leaves a `pending` review (case 5 shows one such state; exercise 6 shows another).

Nothing here verifies that the snapshot is *used*: the stream route still loads live rules and the active template (`src/app/api/reviews/[id]/stream/route.ts:23-28`). Treat the six passing cases as route-contract evidence for POST only.
