# Worked change: use the submitted rules snapshot

The stale pattern was conceptually:

```ts
const existingRules = await loadRules(projectId);
const review = await insertReview({ status: "pending" });
if (input.rules) await saveRules(projectId, input.rules);
const storedMetadata = { source, rules: existingRules };
await updateReview(review.id, { sourceMetadata: storedMetadata });
return NextResponse.json({ sourceMetadata: review.sourceMetadata });
```

Before the fix, persisted metadata used old rules while the response reused the initial insert metadata, which lacked finalized rules and template. The staged route instead resolves a final value as it handles the optional write:

```ts
const reviewMetadata = {
  ...sourceMetadata,
  template,
  rules: parsedRules?.success ? parsedRules.data : rules ? { ...rules } : undefined
};
// After optional rules persistence succeeds:
await db.update(reviews).set({ sourceMetadata: reviewMetadata })
  .where(eq(reviews.id, row.id));
// The response uses this same object as its sourceMetadata.
```

The exact names and query shapes should be read in [route.ts](../src/app/api/reviews/route.ts); this snippet explains the data flow. Trace: old rules loaded -> submitted rules parsed -> update or insert completes -> metadata uses parsed submitted rules -> response reuses metadata. Persistence calls do not return the final rules row; generated database fields are not added to the submitted snapshot. The runtime test asserts that the body equals persisted metadata and contains `newRules`, while the old object remains unchanged in the fixture.

This does not make the operations atomic. A review insert can precede a rules error, and separate writes can diverge after an unexpected failure. A reviewer should request a transaction only with a database-capable test and a clear retry policy.

A reviewer should compare the final metadata object with the JSON response rather than merely checking that both contain a rules-looking field. Equality matters because callers may immediately render the response while later audit code reads the stored review. The runtime case makes this comparison explicit.
