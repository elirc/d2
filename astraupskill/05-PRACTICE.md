# Graduated practice

Level one: predict the final rules and writes for four inputs: submitted new rules with old rules present; submitted rules with no row; omitted rules with old rules present; omitted rules with no row. Record whether the branch updates, inserts, or skips project rules, and whether metadata has a `rules` property.

Level two: draw the call sequence for a successful submitted-rules request. Include validation, project lookup, source normalization, optional selected-template lookup, review insert, rules persistence, metadata update, and response. Mark the first point where a pending review exists. Ask what remains if the next call throws.

Level three: modify the test fixture on paper so metadata update fails after rules persistence. Decide which records are now divergent and propose either a transaction boundary or a repair job. State what evidence you would need before choosing either. Do not claim the current route rolls back.

Level four: design a replay policy. Would a request key be stored with the review, or would the route reuse a source digest? Define ownership, expiration, conflict response, and retry behavior. Explain why the current six cases do not establish idempotency. Self-grade on branch prediction, trace completeness, failure analysis, and honest boundaries. A strong answer links each claim to route code or an executed test case rather than to a generic REST rule.

For an independent submission, include one negative assertion that no metadata update occurs after rules failure and one positive assertion that the response exactly equals the stored metadata. Explain why these assertions are stronger than checking only HTTP status.

Compare the submitted-rules branch with the omitted-rules branch at field level. Parsed input has the validation schema shape, while an existing row can also contain database identifiers. This patch preserves that distinction. A future canonical snapshot schema should explicitly select fields and test both branches before changing compatibility.
