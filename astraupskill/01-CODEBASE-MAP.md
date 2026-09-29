# Codebase map: review POST from request to response

Begin at [route.ts](../src/app/api/reviews/route.ts). The POST handler parses JSON, validates the discriminated review source through `reviewSourceSchema`, loads the project, normalizes the submitted source, builds initial metadata, and loads a specifically requested prompt template if present. It then inserts a review record, loads existing project rules, handles submitted rules, resolves the effective template, updates review metadata, and returns JSON. The route's database and validation imports are visible in the staged source; the runtime test supplies explicit doubles for those boundaries.

The rules path has three states. If request rules are submitted, they are the candidate final snapshot. If a project rules row exists, the route updates it; otherwise it inserts one. If rules are omitted, the existing project snapshot remains available. If neither exists, metadata omits the `rules` property after JSON serialization. The fix ensures the metadata update and response use the same final value rather than the stale pre-update object.

Trace table: request -> schema validation -> project lookup -> normalize source -> optional selected-template lookup -> insert review -> load rules -> update or insert rules if submitted -> resolve template -> assemble review metadata -> update review -> response. Early missing project and invalid source stop before review insertion. A rules persistence failure escapes before metadata update and success response, while the inserted review can remain pending because writes are not wrapped in one transaction.

Do not infer authentication or route authorization from this focused map. The test stubs dependencies intentionally and proves the handler's contract at those seams. Read the exact baseline in `astraupskill/snapshots/reviews-route.ts.original.txt` before reviewing the staged route.

There are two template lookup paths: an explicit template is checked before insertion, while the active default is loaded afterward. Neither path changes the origin of accepted rules: metadata uses parsed request data after a successful write, not a returned database row.
