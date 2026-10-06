# Graduated practice

Exercises 1-6 add cases to `tests/runtime-review-metadata.test.mjs` (or a copy of it) and are checked by running:

```bash
node --experimental-vm-modules --test tests/runtime-review-metadata.test.mjs
```

Exercises 7-9 are review exercises on code that is not covered by any test; their checks are things you can confirm by reading or `grep`. Exercises 3-6 were written against the fixture and run on 2026-10-06 (10/10 passed with the two fixture options described in exercises 3 and 6).

## Level 1 - predict and confirm

**1. Predict the branch.**
- Goal: For four inputs - submitted rules with a row; submitted rules without a row; omitted rules with a row; omitted rules without a row - write down (a) the rules write (update / insert / none), (b) the `calls` array, and (c) whether the response has a `rules` key.
- Check: compare with the table in [04](04-TESTING-AND-DEBUGGING.md) and with the `assert.deepEqual(f.calls, ...)` lines in cases 1-3. Case 4 has no `calls` assertion - what would it be? (Answer in 06.)

**2. Watch it fail.**
- Goal: Do both failure-lab mutations in [04](04-TESTING-AND-DEBUGGING.md).
- Check: 4 failures for the response mutation, 2 for the rules mutation. Explain in one sentence each why case 4 fails under the first mutation but not the second.

## Level 2 - extend the fixture

One trap before you start: objects created inside the route run in a separate VM context, so `assert.deepEqual` from `node:assert/strict` reports "same structure but not reference-equal" when you compare them directly with a literal from the test file (their prototypes come from a different realm). Wrap them with the file's `plain()` helper (`JSON.parse(JSON.stringify(value))`, line 33), exactly as the shipped cases do.

**3. An unknown selected template.**
- Goal: Prove what happens when `promptTemplateId` names a template that does not exist in the project (`route.ts:65-73`, `115-116`).
- Hint: the fixture's `promptTemplates.findFirst` always returns a template. Change it to `async () => options.noTemplate ? undefined : ({ systemPrompt: 'Review carefully' })`, then call `fixture({ noTemplate: true })` and `run({ promptTemplateId: '00000000-0000-0000-0000-000000000000' })`.
- Check: the status is 200 and `Object.hasOwn(body.sourceMetadata, 'template') === false`. Then write one sentence: should this be a 404? (There is no right answer in the code - but the current behaviour is silent.)

**4. Project context filtering.**
- Goal: Send `projectContext: [{path:'a.ts',content:'x'},{path:'',content:'y'},{path:'b.ts',content:''}]`.
- Check: `body.sourceMetadata.projectContext` deep-equals `[{path:'a.ts',content:'x'}]` (filter at `route.ts:54-55`). Note that real Zod would reject the empty `path` already (`schemas.ts:6`, `min(1)`) but would accept the empty `content` - the route filter is the only thing removing that entry.

**5. GitHub PR metadata.**
- Goal: Send `{ inputType: 'github_pr', githubPrUrl: 'https://github.com/o/r/pull/1' }`.
- Check: `body.sourceMetadata.githubPrUrl` equals the URL and `inputType` is `'github_pr'`. Why does this pass even though the payload still contains `diff: 'diff'` from `run()`? (Because the schema and ingestion are stubbed - see [02](02-CONCEPTS.md) section 5.)

**6. Failure after the rules write.**
- Goal: Add an option `metadataError` that makes the `update(reviews)` branch throw, and write a case for it.
- Check: `POST` rejects with your sentinel, `f.calls` is `['insert-review','update-rules','update-metadata']`, and `plain(f.rules())` deep-equals `newRules` - proving the project rules changed while the review kept its initial metadata. This is the divergent state chapter 02 describes; your test makes it concrete.

## Level 3 - review what the tests cannot see

**7. The snapshot nobody reads.**
- Goal: Decide whether the fix is complete from the user's point of view.
- Check: `grep -n "findFirst" "src/app/api/reviews/[id]/stream/route.ts"` shows three queries (review, active template, current rules at lines 15, 23, 26), and `streamReviewForDiff` receives `template?.systemPrompt` and the live `rules` (lines 50-59). Your write-up must name the user-visible bug: a review created with `promptTemplateId` runs with the project's *active* template instead.

**8. A password hash on a public endpoint.**
- Goal: Review `GET /api/reviews/[id]` and the share routes together.
- Check: `src/app/api/reviews/[id]/route.ts:25` includes `shareLinks: true`, so the response contains every share link row, including `passwordHash` (`src/lib/db/schema.ts:117`). The hash is unsalted SHA-256 (`src/app/api/reviews/[id]/share/route.ts:11`), compared with `!==` (`share/[token]/route.ts:29`), and the password travels in the query string (`share/[token]/route.ts:15`). Your comment should rank these by impact and propose the fix for each (select explicit columns; a slow salted hash; send the password in a POST body).

**9. Reconnect means re-run.**
- Goal: Work out what happens when the `EventSource` connection drops mid-review.
- Check: the stream route has no status guard - `grep -n "status" "src/app/api/reviews/[id]/stream/route.ts"` only finds the 404 response (line 20) and the forwarding of `status` progress events (lines 48, 80-81), never a check of `review.status` - and `streamReviewForDiff` sets `running` unconditionally (`src/lib/review/anthropic-review.ts:71`) and inserts each finding with a fresh UUID (line 133). Browsers retry an `EventSource` automatically after a network error, so a reconnect re-runs the whole review, pays for the tokens again and duplicates findings. Propose a guard (for example "only `pending` reviews may stream", set atomically with an `UPDATE ... WHERE status = 'pending' RETURNING`).

## Level 4 - design

**10. Atomicity and replay.** Using your exercise 6 test as evidence, choose between a transaction around lines 75-131 and a repair state with a reconciliation job. Then design a replay policy (request key vs source digest) and state why the six existing cases do not establish idempotency. A strong answer cites route line numbers and the specific calls array that proves each failure state.
