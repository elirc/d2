# Solutions and review rubric

## 1. Predict the branch

| Input | Rules write | `calls` | `rules` key in response |
|---|---|---|---|
| submitted, row exists | update | `insert-review, update-rules, update-metadata` | yes, = submitted |
| submitted, no row | insert | `insert-review, insert-rules, update-metadata` | yes, = submitted |
| omitted, row exists | none | `insert-review, update-metadata` | yes, = copy of row (with `id`, `projectId`) |
| omitted, no row | none | `insert-review, update-metadata` | no |

Case 4 in the test file does not assert `calls`; adding `assert.deepEqual(f.calls, ['insert-review','update-metadata'])` would pin it.

## 2. Watch it fail

Response mutation (`row.sourceMetadata`): cases 1-4 compare the body with stored metadata, and the insert-time metadata lacks `template` (and `rules`), so all four fail - case 4 included, because the fixture always supplies a template. Rules mutation (`rules ? {...rules} : undefined`): only cases 1 and 2 submit rules, so only they can observe the old-rules snapshot.

## 3-6. Fixture extensions

Working versions of the extra cases, each to be added below the shipped ones (they use `fixture`, `plain`, `newRules` from the same file):

```js
// fixture change for 3: promptTemplates: { findFirst: async () => options.noTemplate ? undefined : ({ systemPrompt: 'Review carefully' }) }
test('unknown selected template is silently dropped', async () => {
  const f = await fixture({ noTemplate: true });
  const res = await f.run({ promptTemplateId: '00000000-0000-0000-0000-000000000000' });
  assert.equal(res.status, 200);
  assert.equal(Object.hasOwn((await res.json()).sourceMetadata, 'template'), false);
});

test('project context entries with empty path or content are dropped', async () => {
  const f = await fixture();
  const body = await (await f.run({ projectContext: [{ path: 'a.ts', content: 'x' }, { path: '', content: 'y' }, { path: 'b.ts', content: '' }] })).json();
  assert.deepEqual(body.sourceMetadata.projectContext, [{ path: 'a.ts', content: 'x' }]);
});

test('github_pr metadata keeps the URL', async () => {
  const f = await fixture();
  const body = await (await f.run({ inputType: 'github_pr', githubPrUrl: 'https://github.com/o/r/pull/1' })).json();
  assert.equal(body.sourceMetadata.githubPrUrl, 'https://github.com/o/r/pull/1');
});

// fixture change for 6: in the update(reviews) branch, after calls.push('update-metadata'), add
//   if (options.metadataError) throw options.metadataError;
test('metadata failure after the rules write leaves rules changed', async () => {
  const sentinel = new Error('metadata unavailable');
  const f = await fixture({ metadataError: sentinel });
  await assert.rejects(f.run({ rules: newRules }), (error) => error === sentinel);
  assert.deepEqual(f.calls, ['insert-review', 'update-rules', 'update-metadata']);
  assert.deepEqual(plain(f.rules()), newRules);
});
```

With both fixture changes the file runs 10 cases, all passing (verified 2026-10-06). Exercise 3's sentence: a 404 is defensible because the caller asked for something specific and silently got the active template instead (or, after exercise 7, nothing at all).

## 7. The snapshot nobody reads

Model review comment: "The POST now snapshots the submitted rules and selected template correctly, but `GET /api/reviews/[id]/stream` ignores both: it re-queries the active template and the current rules (`stream/route.ts:23-28`) and passes those to the model (lines 50-59). A review created with `promptTemplateId` therefore runs with the wrong prompt, and a rules change between POST and stream silently changes the review. Suggest reading `rules` and `template` from `review.sourceMetadata`, falling back to the live tables only for reviews created before the snapshot existed." Grade: full marks only if the user-visible consequence (wrong template) is stated, not just "inconsistent".

## 8. Share-link secrets

Ranked: (1) `shareLinks: true` on an unauthenticated GET exposes every link's `slug` *and* `passwordHash` to anyone with the review id - the slug is the share token, and with the hash in hand a private link's password can be attacked offline; (2) unsalted SHA-256 is fast to brute-force for short passwords (minimum length 6, `schemas.ts:46`); (3) the password in `?password=` lands in access logs and browser history; (4) `!==` on hex strings is not constant-time - real but lowest impact here. Fixes: select explicit columns (no `passwordHash`, and arguably no `slug`) in the review GET; `scrypt`/`argon2` with a per-row salt; POST the password; `crypto.timingSafeEqual`.

## 9. Reconnect means re-run

The browser retries an `EventSource` after a dropped connection; each retry hits a route that unconditionally restarts `streamReviewForDiff`, which flips status to `running`, calls the model again, and inserts new findings with new UUIDs. Result: duplicated findings, doubled cost, token counts overwritten by the last run. A compare-and-set (`UPDATE reviews SET status='running' WHERE id=$1 AND status='pending' RETURNING id`) at the top of the stream route, with a 409 for anything else, makes the run at-most-once; a replay of already-stored findings for completed reviews would make reconnect useful rather than merely safe.

## 10. Atomicity and replay

A transaction over lines 75-131 is the simplest fix if the external call (`normalizeReviewSource`, which may hit GitHub) stays *outside* it - do the network call first, then open the transaction for the insert, rules write and metadata update. A request key stored with the review makes retries idempotent; a source digest would wrongly merge two intentional reviews of the same diff. The six shipped cases exercise one request each, so they say nothing about replay.

## Review rubric (10 points)

- 2 - final snapshot consistency (storage == response, one value)
- 2 - all three rules states, including the no-key case
- 2 - write order and the exact failure states (with a `calls` array as evidence)
- 2 - names at least one consumer-side issue (exercise 7 or 9), not just the route
- 2 - honest limits: no claim of rollback, real validation, auth, or idempotency
