# Codebase map: review POST from request to response

Begin at [route.ts](../src/app/api/reviews/route.ts). The file exports `GET` (lines 8-36, list reviews with filters) and `POST` (lines 38-139, create a review). This course is about `POST`.

## POST, step by step

| Step | Lines | What happens | Exit if it fails |
|---|---|---|---|
| Parse + validate | 39-43 | `request.json()`, then `reviewSourceSchema.safeParse(body)` - a Zod discriminated union on `inputType` (`src/lib/validation/schemas.ts:50-95`). | 400 with `parsed.error.issues`; nothing written |
| Project lookup | 45-51 | `db.query.projects.findFirst` by `source.projectId`. | 404; nothing written |
| Normalize | 53 | `normalizeReviewSource(source)` turns any input mode into one unified diff (`src/lib/review/ingest.ts`). For `github_pr` this is a network call to GitHub. | throws; nothing written |
| Initial metadata | 54-63 | Builds `sourceMetadata`: the PR URL, file paths, non-empty `projectContext` entries, and `inputType`. Context entries with an empty `path` or `content` are dropped (line 55). | - |
| Selected template | 65-73 | Only if `promptTemplateId` was sent: load that template scoped to the project. A missing template is **not** an error - `projectTemplate` is just `undefined`. | - |
| Insert review | 75-90 | `status: "pending"`, `unifiedDiff`, initial metadata; `.returning({ id, sourceMetadata })`. | 500 if no row |
| Load rules | 92-94 | Current `projectRules` row for the project, if any. | - |
| Persist submitted rules | 95-113 | If `source.rules` parses, update the existing row or insert a new one. | throws; **review row stays `pending`** |
| Resolve template | 115-119 | Selected template's prompt, or else the project's active template. | - |
| Final metadata | 121-126 | `reviewMetadata = { ...sourceMetadata, template, rules }`, where `rules` is the submitted rules if any, else a copy of the existing row, else `undefined`. | - |
| Update review | 128-131 | Write `reviewMetadata` to the review. | throws; review `pending` with initial metadata |
| Respond | 133-138 | `{ reviewId, unifiedDiff, sourceMetadata: reviewMetadata, status: "pending" }`. | - |

The first point at which state exists is line 75. Everything that can fail after it (rules write, template query, metadata update) leaves a `pending` review behind, because nothing is wrapped in a transaction.

## The three rules states

- **Submitted** (`source.rules` present): it becomes the snapshot, and the project row is updated (if one exists) or inserted.
- **Omitted, existing row**: the existing row is copied into the snapshot unchanged - including its database fields such as `id` and `projectId`.
- **Omitted, no row**: `rules: undefined`, which `JSON.stringify` drops, so the stored and returned metadata have no `rules` key at all.

The submitted and existing shapes differ: the submitted object has only the schema fields (`language`, `framework`, `preferredPatterns`, `ignorePatterns`), while the copied row also has identifiers. Downstream readers must cope with both.

## Where the review goes next

The browser (`src/components/review/review-workspace.tsx:109-120`) POSTs, reads `reviewId`, and opens `new EventSource("/api/reviews/<id>/stream")`. That route (`src/app/api/reviews/[id]/stream/route.ts`) loads the review, then **independently** loads the project's active template (lines 23-25) and current rules (lines 26-28) and passes those - not `review.sourceMetadata.rules` or `.template` - to `streamReviewForDiff` (lines 50-59). Only `sourceMetadata.projectContext` is read back from the snapshot (lines 29-40). `streamReviewForDiff` (`src/lib/review/anthropic-review.ts:49`) sets the review to `running` (line 71), inserts one `review_findings` row per finding as tool calls complete (line 133), and finally writes `complete` with token counts and an estimated cost.

When the stream emits `done`, the browser fetches `GET /api/reviews/[id]` (`src/app/api/reviews/[id]/route.ts`) for the final record.

## Other routes you will meet

| Route | File | Notes |
|---|---|---|
| `GET /api/reviews/[id]` | `src/app/api/reviews/[id]/route.ts` | Review + findings ordered by `startLine` + `shareLinks: true` (line 25) |
| `POST /api/reviews/[id]/share` | `src/app/api/reviews/[id]/share/route.ts` | Random UUID slug, optional password, optional expiry |
| `GET /api/reviews/share/[token]` | `src/app/api/reviews/share/[token]/route.ts` | Expiry -> 410, private without the right `?password=` -> 403 |
| `GET /api/reviews/[id]/export` | `src/app/api/reviews/[id]/export/route.ts` | Markdown/PDF via `src/lib/export/review-export.ts` |
| `/api/projects`, `/api/projects/[id]/templates`, `/api/dashboard`, `/api/github/*` | under `src/app/api/` | Project config, aggregates, PR resolution and comment posting |

None of these routes check who the caller is; there is no authentication layer anywhere in `src/`.
