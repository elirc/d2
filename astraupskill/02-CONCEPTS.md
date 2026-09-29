# Concepts: snapshots, final metadata, and atomicity

A review record stores source metadata so later readers can reproduce the context used for analysis. Project rules are mutable configuration. When a request submits new rules, the review should point to the submitted snapshot, while the project rules row should be updated or created. Returning the old rules object creates a split-brain response: storage receives one value and the caller sees another. The fix establishes one final rules value for both metadata and response.

This is a consistency improvement, not a transaction. The route still performs separate review insertion, rules persistence, and review metadata update operations. If rules persistence fails after the review insert, the pending review can remain. If metadata update fails after rules persistence, the project rules can be current while the review lacks the snapshot. A transaction or compensating workflow would be a broader change requiring database behavior tests.

Optionality is a data contract. Submitted rules take precedence over old rules. Omitted rules preserve an existing project snapshot. With neither source, JSON serialization omits the property rather than manufacturing an empty object. That distinction affects downstream readers and should be preserved in tests.

Authorization and validation are separate boundaries. The schema decides whether the source shape is acceptable; project lookup decides whether the target exists; an authenticated policy would decide whether the caller may review it. The six cases do not prove those policies. Nor does consistent metadata make a repeated POST idempotent: a replay can still insert another pending review unless a request key and durable result policy exist.
