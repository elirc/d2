# Trace lab: six POST paths, then the stream

Use the test fixture's values: `oldRules` (with `id: 'rules-1'`), `newRules`, `project-1`, and a `diff` input.

## Trace 1 - submitted rules, row exists (case 1)

`reviewSourceSchema.safeParse` succeeds (line 40) -> project loads (45-47) -> `normalizeReviewSource` returns the diff (53) -> no `promptTemplateId`, so `projectTemplate` is `null` (65-73) -> review inserted as `pending` (75-85) -> `oldRules` loaded (92-94) -> `parsedRules.success` (95) -> `update(projectRules)` (98-103) -> active template loaded (117-119) -> `reviewMetadata` built with `newRules` (122-126) -> `update(reviews)` (128-131) -> JSON response with the same object (133-138). `oldRules` survives only as the value that was overwritten.

## The six cases at a glance

| Case | Rules source | Rules write | Metadata / response | Failure boundary | Test lines |
| --- | --- | --- | --- | --- | --- |
| update | submitted | update (98-103) | new snapshot | none | 34-39 |
| create | submitted | insert (105-111) | new snapshot | none | 40-44 |
| omitted | existing row | none | copy of row | none | 45-49 |
| absent | none | none | no `rules` key | none | 50-53 |
| persistence error | submitted | throws | nothing stored, no response | after review insert (75) | 54-58 |
| invalid / missing | - | none | 400 / 404 | before review insert | 59-62 |

## Trace 2 - failure after the insert (case 5)

Mark the state when the rules update throws: one `reviews` row with `status: 'pending'` and the initial metadata (no `template`, no `rules`); `project_rules` unchanged; the error propagates out of `POST`, so Next returns a 500. Now ask the operator question: how would you find such rows later? Something like `SELECT id FROM reviews WHERE status = 'pending' AND created_at < now() - interval '10 minutes'` - and note that nothing in the code runs such a query today.

## Trace 3 - what consumes the review

Continue trace 1 into the browser and the stream route:

1. `review-workspace.tsx:109-118` POSTs and reads `reviewId` and `unifiedDiff`.
2. Line 120 opens `new EventSource("/api/reviews/<id>/stream")`.
3. `stream/route.ts:15-21` loads the review (404 if missing).
4. Lines 23-28 load the **active** template and the **current** rules - not the snapshot.
5. Lines 29-40 rebuild `contextFiles` from `sourceMetadata.projectContext` - the only part of the snapshot that is read back.
6. Line 50 iterates `streamReviewForDiff(...)`; each yielded event is re-emitted as an SSE `event:` line (lines 62-85).
7. `anthropic-review.ts:71` sets `running`; per chunk it calls the model with `stream: true`; each completed tool call is validated with `reviewFindingSchema` and inserted (line 133); at the end it writes `complete`, token counts and estimated cost.
8. On `done`, the browser closes the stream and fetches `GET /api/reviews/<id>` for the final record (`review-workspace.tsx:147-154`).

Write down, at step 4, which values would differ from the snapshot if (a) the user chose a non-default template, or (b) someone edited the project's rules between POST and stream. That is the gap exercise 7 asks you to review.

## Senior extension

Sketch a transaction trace for lines 75-131 with explicit commit and rollback points, keeping `normalizeReviewSource` (a possible GitHub call) outside it. List which Drizzle calls must move onto the transaction handle. Keep it labelled as a design: the existing six cases run against doubles and say nothing about transaction semantics.
