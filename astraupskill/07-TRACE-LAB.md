# Trace lab: six POST paths

Use `oldRules`, `newRules`, project-1, and a valid diff. First trace a submitted update: validation succeeds; project loads; source normalizes; a selected template loads if requested; review inserts; existing rules load; project rules update completes without returning a row; the effective template resolves; metadata writes parsed new rules; response returns the same object. The old rules remain only as historical input.

Trace table:

| Case | Rules source | Rules write | Metadata/response | Failure boundary |
| --- | --- | --- | --- | --- |
| update | submitted | update | new snapshot | none |
| create | submitted | insert | new snapshot | none |
| omitted | existing | none | old snapshot | none |
| absent | none | none | property omitted | none |
| persistence error | submitted | throws | no metadata/success | after review insert |
| invalid/missing | none usable | none | error status | before review insert |

Now trace a failure after the review insert. Mark the review's pending state, the untouched metadata, and the absent success response. Then ask what a later operator would query to find such records. This is a workflow observability question, not evidence that the current route repairs them.

For a senior extension, add a transaction trace with explicit commit and rollback points and list the ORM calls that would need one connection. Keep it hypothetical unless executed against the actual ORM. The existing six cases validate the table's branch outcomes through doubles, not transaction semantics.

Compare the submitted-rules branch with the omitted-rules branch at field level. Parsed input has the validation schema shape, while an existing row can also contain database identifiers. This patch preserves that distinction. A future canonical snapshot schema should explicitly select fields and test both branches before changing compatibility.
