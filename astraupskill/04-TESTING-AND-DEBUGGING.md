# Testing and debugging the POST contract

## Run it

```bash
node --experimental-vm-modules --test tests/runtime-review-metadata.test.mjs
```

No `npm install` is needed: the test imports nothing outside Node's standard library. Node >= 22.13 is required because the loader uses `stripTypeScriptTypes` from `node:module`. Expect `# tests 6 / # pass 6 / # fail 0`.

## How the loader works

`tests/helpers/load-typescript.mjs` (56 lines) is the reason this test exercises the real route instead of a copy:

- It reads the actual `.ts` source and strips types with `stripTypeScriptTypes(original, { mode: 'transform' })` (line 38), then evaluates it as a `vm.SourceTextModule` in a fresh context (line 39).
- Its linker (lines 44-50) resolves each `import` in a fixed order: an explicit stub if the test supplied one; three allowed Node built-ins; `@/...` aliases to `src/`; relative paths to real source files. Anything else throws `Unstubbed external dependency: <name>. Supply an explicit test contract.`
- So when the route imports `drizzle-orm`, `next/server`, `@/lib/db/client`, `@/lib/db/schema`, `@/lib/validation/schemas` and `@/lib/review/ingest`, the test must stub every one of them (`tests/runtime-review-metadata.test.mjs:23-29`). Forgetting one is a loud failure, not a silent fallback to the real module.

The practical upshot: if you add a new import to `route.ts`, this test will fail until you add a stub - which is a feature. It forces you to decide what contract the new dependency has.

## How the fixture works

`fixture(options)` (`tests/runtime-review-metadata.test.mjs:8-32`) builds a fake `db` that:

- answers `query.projects.findFirst`, `query.projectRules.findFirst` and `query.promptTemplates.findFirst` from the `options` flags (`missingProject`, `noRules`);
- records every write into `calls` as `'insert-review'`, `'insert-rules'`, `'update-rules'` or `'update-metadata'`;
- captures the metadata written to the review (`stored()`) and the rules written (`rules()`);
- throws `options.rulesError` from either rules write, to simulate a persistence failure;
- asserts that the metadata update targets `['eq', 'review.id', 'review-1']`, so a wrong `WHERE` would fail the test.

`run(input)` calls the real `POST` with a minimal request object whose `json()` returns a valid `diff` payload merged with `input`.

Two stubs are deliberately simpler than production: both Zod schemas always succeed (unless `invalid` is set), and `normalizeReviewSource` always returns `'normalized diff'`. A test that depends on real validation behaviour - for example "invalid rules return 400" - cannot be written against this fixture without replacing those stubs.

## The six cases as a branch matrix

| # | Lines | Branch | Key assertions |
|---|---|---|---|
| 1 | 34-39 | submitted rules, row exists | body == stored; rules == `newRules`; template == `'Review carefully'`; calls `insert-review, update-rules, update-metadata`; `oldRules` unmutated |
| 2 | 40-44 | submitted rules, no row | insert branch; `projectId` set on the inserted row |
| 3 | 45-49 | omitted rules, row exists | snapshot == `oldRules`; no rules write |
| 4 | 50-53 | nothing anywhere | no own `rules` key after JSON |
| 5 | 54-58 | rules write throws | the exact sentinel rejects `POST`; calls stop at `update-rules`; nothing stored |
| 6 | 59-62 | missing project / invalid source | 404 / 400; `calls` empty |

## Debugging order

When a case fails, read in this order: `f.calls` (did the right writes happen, in order?), then `f.stored()` (what was persisted?), then the response body. A response/storage mismatch means two values are being assembled. An unexpected write on invalid input means validation moved below a write. A rules error that still reaches `update-metadata` means something is catching and swallowing it.

## Failure lab: make it red on purpose

Do one at a time; restore with `git checkout -- src/app/api/reviews/route.ts` afterwards. Both were run on 2026-10-06 and the counts below are what the runner printed.

1. **Return the insert's metadata.** Change line 136 to `sourceMetadata: row.sourceMetadata,`. Expect **4 failures** (cases 1-4) and 2 passes. Case 4 fails too, even though no rules exist anywhere, because the response now lacks the `template` that was stored.
2. **Snapshot the old rules.** Change line 125 to `rules: rules ? { ...rules } : undefined`. Expect **2 failures** (cases 1 and 2, the submitted-rules cases) and 4 passes. The omitted-rules cases cannot see this bug, which is why the matrix needs both.

If either count differs, read the first failing assertion before changing anything else.

## What this test does not cover

No real database, no real Zod, no Next request pipeline, no transaction semantics, no authentication, and nothing about the stream route that consumes the review. Say so in any review comment that cites this test.
