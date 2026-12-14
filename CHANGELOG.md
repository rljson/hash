# Changelog

## [Unreleased]

### Type-only imports for types

- `Json`, `JsonArray`, `JsonValue` and `ApplyConfig` are imported with
  `type`. A package that compiles the sources of this one file by file —
  as it does when it resolves `@rljson/hash` to a sibling checkout — no
  longer fails to load them at runtime.

### Tests before the build, not inside it

- `pnpm run build` runs the tests through `prebuild` instead of starting
  with `pnpm test`. `gg do publish` runs the tests itself, only where the
  checks have not passed for the released state, builds with
  `--config.enable-pre-post-scripts=false` and uploads with
  `--ignore-scripts`, so a release no longer runs the whole test suite a
  second time after the merge.

### The rljson DNA 0.4.0: docs language first, no prompts hook

- `@rljson/dna-rljson` 0.4.0, on dna-gg 2.0: the guides and templates of the
  DNA live in `doc/en/`, `doc/de/` and `doc/fa/`. The Claude Code hook that
  would keep every prompt in a project management repo is gone, with
  `.claude/hooks` and `.claude/settings.json`. New are the architecture guide
  and the `/gg-review-architecture` skill.
- The own documentation follows: `doc/<file>` to `doc/en/<file>`. The links
  point to the new places.

## [0.0.21]

### CLAUDE.md keeps this repo's own rules

- The rules every rljson repo shares (coverage, pinning, docs, releases,
  reviews) come with the rljson DNA: `doc/guides/rljson-guide.md` and
  `doc/guides/for-ai/rljson-review-guide.md`. `CLAUDE.md` no longer repeats
  them and no longer describes the old `gg one` workflow.

## [0.0.20]

### Developed in gg tickets

- **Developed in gg tickets.** The repo carries the rljson DNA (`@rljson/dna-rljson`): gg's `/gg-*` skills, the guides and the quick check (`.github/workflows/quick_check.yaml`).
- **Pull requests are checked by the quick check** (`gg one did commit`: every commit went through gg's local lint, tests and coverage). `Build and Test` runs on `main` after the merge.
- **vitest also runs `test/**/*.test.ts`,** where gg's release writes the version test.
- **`minimumReleaseAgeExclude: ['@rljson/*']`:** pnpm 11 holds back packages younger than a day, and a release of the chain installs versions published minutes earlier.
- **Dependencies raised to their newest versions** (TypeScript 6 among them).

## [0.0.17]

- BREAKING CHANGES:
  - Changed hash calculation for floating point numbers
  - IMPORTANT: JSON WITH FLOATING POINT NUMBERS WILL CREATE DIFFERENT HASHES

## [0.0.13]

- BREAKING CHANGES:
  - `applyInPlace` and `hip` take ApplyConfigs now
  - `applyInPlace`, `hip`, `apply`, `hsh` return the original objects
  - They do not the `Hashed` version

## [0.0.2]

Initial commit.
