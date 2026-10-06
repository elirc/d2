# Worked change: use the submitted rules snapshot

## The actual diff

Run this yourself from the repository root:

```bash
diff astraupskill/snapshots/reviews-route.ts.original.txt src/app/api/reviews/route.ts
```

The whole fix is three hunks. Before (snapshot lines 121-131):

```ts
  await db
    .update(reviews)
    .set({ sourceMetadata: { ...sourceMetadata, template, rules: rules ? { ...rules } : undefined } })
    .where(eq(reviews.id, row.id));

  return NextResponse.json({
    reviewId: row.id,
    unifiedDiff,
    sourceMetadata: row.sourceMetadata,
    status: "pending"
  });
```

After (`src/app/api/reviews/route.ts:121-138`):

```ts
  // Snapshot the rules accepted for this review, after any rules write succeeds.
  const reviewMetadata = {
    ...sourceMetadata,
    template,
    rules: parsedRules?.success ? parsedRules.data : rules ? { ...rules } : undefined
  };

  await db
    .update(reviews)
    .set({ sourceMetadata: reviewMetadata })
    .where(eq(reviews.id, row.id));

  return NextResponse.json({
    reviewId: row.id,
    unifiedDiff,
    sourceMetadata: reviewMetadata,
    status: "pending"
  });
```

## What each change fixes

1. **The rules value.** `rules` is the row loaded at lines 92-94, *before* the submitted rules were written. Using it meant the snapshot recorded the old rules whenever new ones were submitted. The new expression prefers `parsedRules.data` - the exact submitted value that lines 98-111 just persisted.
2. **The response.** `row.sourceMetadata` came from the insert's `.returning(...)` at line 85, i.e. the initial metadata without `template` or `rules`. Returning it meant the caller never saw what was stored. Now both use the same object.
3. **Naming the value once.** Building `reviewMetadata` as a named constant makes "storage and response agree" true by construction rather than by two expressions that happen to match. That is the reusable habit: when two outputs must agree, compute the value once and pass the same reference to both.

## What did not change

- Ordering: the rules write already came before the metadata update in the original; the fix only changed which value is snapshotted.
- The submitted rules are not re-read from the database after the write, so database-generated fields never enter the snapshot on the submitted path. On the omitted path, the copied row does include `id` and `projectId`. The test fixture's `oldRules` includes both, so the omitted-rules case asserts that shape.
- No transaction was added, and the stream route still ignores the snapshot (see [02](02-CONCEPTS.md), section 2).

## How the test proves it

`tests/runtime-review-metadata.test.mjs:34-39` submits `newRules` with `oldRules` present and asserts three things a weaker test would skip:

- `body.sourceMetadata` deep-equals the stored metadata (after a JSON round-trip, since the response is JSON);
- `body.sourceMetadata.rules` deep-equals `newRules`, not `oldRules`;
- the call order is exactly `['insert-review', 'update-rules', 'update-metadata']`.

If you revert only the response line, four of six cases fail; if you revert only the rules expression, two fail. Chapter 04's failure lab walks through both.
