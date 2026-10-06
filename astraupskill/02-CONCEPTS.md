# Concepts: snapshots, final metadata, and atomicity

## 1. A snapshot versus mutable configuration

`project_rules` is mutable configuration: one row per project, overwritten whenever someone submits new rules. A review's `sourceMetadata` is meant to be a snapshot: the context that was in force when *this* review was created, so a later reader can tell why the model said what it said.

Before the fix, the POST route loaded the old rules row, wrote the new rules to `project_rules`, and then snapshotted the **old** row into the review. The response went further astray and returned `row.sourceMetadata` - the metadata from the initial insert, which had neither rules nor template. Storage said one thing, the project table another, and the caller saw a third. That is a split-brain bug: no exception, no failing request, just three disagreeing records.

The fix establishes one final value (`reviewMetadata`, `route.ts:122-126`) and uses it for both the stored metadata (line 130) and the response (line 136).

## 2. A snapshot is only as good as its readers

Ask who reads `sourceMetadata.rules` and `sourceMetadata.template`. Search for it:

```bash
grep -rn "sourceMetadata" src
```

The stream route reads `sourceMetadata` only for `projectContext` (`src/app/api/reviews/[id]/stream/route.ts:29-40`). For rules and template it queries the live tables again (lines 23-28). So the snapshot is accurate but, today, write-only: if rules change between POST and stream - or the user selected a non-default template with `promptTemplateId` - the model runs with the current rules and the *active* template, while the review record claims otherwise. The fix was necessary but not sufficient. A reviewer who stops at "the response now matches storage" misses this; a mid-level reviewer asks "and who consumes it?"

## 3. Consistency is not atomicity

The route performs separate writes: insert review (line 75), update or insert rules (95-113), update review metadata (128-131). There is no `db.transaction`. Consequences you can name precisely:

- Rules write throws -> a `pending` review exists with only the initial metadata, and no success response is sent.
- Metadata update throws -> project rules are already changed, the review has stale metadata, and the caller gets a 500.
- Either way, nothing marks that review as abandoned; a later stream call would still run it.

The fix made the success path consistent. It did not make the failure paths clean. A transaction (or a repair state plus reconciliation job) would be the next change, and it needs a database-backed test to prove it.

## 4. Optional means three states, not two

`rules` can be submitted, omitted with a row present, or omitted with no row. The third case produces `rules: undefined`, which `JSON.stringify` drops - so the stored JSON has no `rules` key at all rather than `"rules": null`. That difference matters to any reader that does `"rules" in metadata`. The fourth test case pins it with `Object.hasOwn(body.sourceMetadata, 'rules') === false`.

## 5. Validation happens twice in production, once in the test

`reviewSourceSchema` already includes `rules: projectRuleSchema.optional()` (`src/lib/validation/schemas.ts:57`, and the same in each branch). So in the running app, invalid rules are rejected with a 400 at line 42, and by line 95 any `source.rules` is already parsed with defaults applied. Line 95 parses it again with `projectRuleSchema`; the `parsedRules?.success === false` branch is unreachable in production. In the test both schemas are stubbed to always succeed, so the test cannot tell the difference. This is a good example of a seam where a stub is *more permissive* than the real dependency - worth knowing before you write a test that relies on the second parse.

## 6. Authorization and idempotency are separate concerns

The schema decides whether the input shape is acceptable; the project lookup decides whether the target exists. Nothing decides whether the caller may use that project - there is no authentication in this app. And consistent metadata does not make a repeated POST safe: two identical requests insert two reviews. Neither the six test cases nor the fix claim otherwise.
