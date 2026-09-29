# Testing and debugging the POST contract

The staged runtime test uses `load-typescript.mjs` to execute the real route source in a VM. It supplies explicit doubles for `drizzle-orm`, database tables, validation schemas, ingestion, and `next/server`. The database double records inserts, updates, conditions, and written metadata. This is stronger than copying the route predicate because the actual POST function runs and its response is parsed as JSON.

The six cases form a branch matrix. Updated rules verify `insert-review`, `update-rules`, and `update-metadata` order plus response/storage agreement. New rules verify the insert branch and project id. Omitted rules verify no rules write and retention of the old snapshot. No existing or submitted rules verifies JSON omission. A rules error verifies the sentinel escapes before metadata update or success response. Missing project and invalid source verify early status responses and zero writes.

When debugging a failure, inspect the calls first, then the stored metadata, then response JSON. A response mismatch points to stale local variables or a second metadata assembly. An unexpected write on invalid input points to validation order. A missing rules insert points to the no-row branch. A rules error that still updates metadata indicates error handling is swallowing the persistence failure.

The test does not open a real database or run the native Next stack. It cannot prove SQL transactions, authentication, ORM serialization, or HTTP middleware. Keep those limitations in the result rather than calling the route "fully integration tested."

A useful debugging artifact is a compact call ledger: operation, arguments, return value, and whether it changes persisted state. The fixture already records operation names; extending that ledger in a future test can expose accidental writes without replacing the route with a fake implementation.
