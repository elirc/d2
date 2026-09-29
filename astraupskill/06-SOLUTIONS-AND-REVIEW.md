# Solutions and review rubric

Level one solution: submitted new rules replace the final value and cause an update or insert; omitted rules retain old rules without a rules write; omission with no old row leaves `rules` absent after JSON serialization. In all successful submitted cases, stored metadata and response body contain the same final rules snapshot. Level two solution: the review becomes pending at insert; rules persistence follows; metadata is updated from the final value; the response reuses that metadata.

Level three solution: a rules persistence error after review insertion leaves a pending review and no metadata update in the tested path. A metadata failure after rules persistence could leave current project rules with incomplete review metadata. A transaction would be appropriate only if the ORM/database supports the required operations and the team accepts its locking and retry behavior. Otherwise a repair state and reconciliation job may be safer.

Level four solution: a request key can map a replay to an existing review, but it needs durable storage and ownership checks. A source digest alone may incorrectly collapse two intentional reviews with identical source. Review rubric: 2 points for final snapshot consistency, 2 for all optional branches, 2 for write order and failure state, 2 for validation and authorization separation, 2 for transaction/idempotency limits.

Before approval, compare the route snapshot, inspect the test's calls, and check that the response is derived from the same metadata written. Reject claims of rollback, live ORM coverage, or replay safety. The bounded fix is correct because it removes stale output while naming the remaining workflow risk.
