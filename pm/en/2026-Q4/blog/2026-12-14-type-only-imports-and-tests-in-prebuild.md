<!--
@license
Copyright (c) rljson

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Type-Only Imports and Tests in Prebuild

## Motivation

- `@rljson/hash` should be quick and safe to release. Until now,
  `pnpm run build` started with `pnpm test`. Every build ran the whole test
  suite, even when the tests had already passed for exactly that state.
- A release that builds after the merge therefore ran all tests a second
  time. This cost time and gave no new information.
- The sources also imported a few pure types, like `Json` or `ApplyConfig`,
  as if they were values. A tool that compiles the sources file by file
  cannot know that these names are types. It keeps the import, and at
  runtime the module has no such export, so loading fails.
- The goal: tests run once, where they are needed, and the sources load
  cleanly no matter how they are compiled.

## Strategy

- Move the test run out of the `build` script into its own `prebuild`
  script.
- Keep the behavior of a plain `pnpm run build` the same: it still runs the
  tests first, because pnpm calls `prebuild` before `build`.
- Let the release tooling skip the `prebuild` step when the tests have
  already passed, by turning off pre and post scripts.
- Mark every import that only brings in types with `type`.
- Note both changes in the CHANGELOG.

## Tests in prebuild

- `package.json` gets a new script: `"prebuild": "pnpm run test"`.
- The `build` script loses its leading `pnpm test &&`. It now only runs
  `vite build`, `tsc` and copies the README and the example into `dist`.
- For developers nothing changes: `pnpm run build` runs `prebuild` first,
  so tests, coverage and lint still guard every local build.
- A release can now build with `--config.enable-pre-post-scripts=false`.
  Then only the build itself runs, without the tests.
- The upload can use `--ignore-scripts`, so `prepublishOnly` does not start
  the build, and with it the tests, once more.
- The result: the tests run once for a released state, not two or three
  times.

## Type-only imports

- `src/hash.ts` now imports `Json`, `JsonArray` and `JsonValue` from
  `@rljson/json` with `type`. The values `copy` and `isBasicType` stay
  normal imports.
- `src/hash.ts` imports `ApplyConfig` from `./apply-config.ts` with `type`.
  `defaultApplyConfig` stays a normal import.
- `src/example.ts` imports `Json` with `import type`.
- A compiler that sees one file at a time now drops these imports. No
  runtime code asks `@rljson/json` for a name it does not export.
- The public API and the hash results stay exactly the same. Only the
  import statements changed.

## Open Points

- Other files in the repo may still import types without `type`. A lint
  rule like `@typescript-eslint/consistent-type-imports` could find and fix
  them automatically; it is not turned on yet.
- Skipping the tests during a release relies on the release tooling
  passing the right pnpm flags. A plain `pnpm publish` without them still
  runs the tests, which is safe but slow.
- The change ships as a patch release. Nothing in the API changed.
