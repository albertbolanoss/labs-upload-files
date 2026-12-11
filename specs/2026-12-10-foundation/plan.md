# Phase 0: Foundation: Plan

Branch: `feat/FR-002-foundation` → PR to `main`
Stack: TypeScript in strict mode on Node.js (`engines.node` floor of 22.12 or later; CI on the active
LTS line); an ESM-only npm package built with plain `tsc` and published to npmjs.com; Vitest with v8
coverage, ESLint and Prettier; GitHub Actions; the npm CLI.

## Tasks

- [ ] F1: Scaffold the package: a `package.json` with `"type": "module"`, an `exports` entry for
      `dist/index.js` and its types, an `engines.node` floor of 22.12 or later (exact floor TBD) and
      `files` limited to `dist/`; a strict `tsconfig.json` that compiles only `src/` and emits
      declarations; a plain `tsc` build script; a placeholder `src/index.ts` with no validation
      logic and no top-level `await`; and a committed `package-lock.json`.
  - [ ] T1: Unit test with Vitest covering AC1, AC2 and AC8: importing the entry point succeeds, and
        a manifest check reads `package.json` and asserts `"type": "module"`, the `exports` entry,
        an `engines.node` floor of 22.12 or later, and that `files` lists only the build output.
- [ ] F2: Add ESLint (configured for TypeScript) and Prettier, and a Vitest config with v8 coverage
      over `src/` and 90% line and branch thresholds. Add the npm scripts the CI jobs call: `lint`,
      `format:check`, `typecheck`, `build` and `test`.
  - [ ] T2: Unit test with Vitest covering AC3: a config check loads the Vitest config and asserts
        the v8 provider, `src/` as the coverage scope and the 90% line and branch thresholds, and
        checks that `package.json` defines the five scripts.
- [ ] F3: Add `.github/workflows/ci.yml`, triggered only by `pull_request` on `main`, with four jobs
      whose names become the required checks: `lint-format`, `typecheck-build`, `test` and `audit`
      (severity threshold TBD). Each job runs `npm ci` on the active LTS line.
  - [ ] T3: TBD, covering AC4. Unit tests can't exercise GitHub Actions, and manual GitHub checks
        weren't selected. So far, the only evidence planned is the implementation PR's own CI run,
        which shows the four checks on a pull request to `main`.
- [ ] F4: Repository settings, done by the owner. Already done on 2026-12-10: the repository is
      public, and the ruleset `main_branch_protecting` on `main` blocks deletion and force pushes,
      requires a pull request (so no direct pushes) and allows only rebase merges. Remaining: add
      the four F3 checks to the ruleset as required status checks; set the required approving
      reviews (0 today, one in `tech-stack.md`; approver TBD); and turn on deleting head branches
      after merge.
  - [ ] T4: TBD, covering AC5. Branch protection is GitHub repository state, which unit tests can't
        reach, and manual GitHub checks weren't selected.
- [ ] F5: Add `.github/workflows/release.yml`, triggered only by pushing a `v*` tag: `npm ci`, the
      build, then a publish to npmjs.com with public access using the publish credential (TBD).
      Pre-release versions get an explicit dist-tag other than `latest`. Then publish the first
      pre-release (version TBD) by pushing its tag on a commit that is on `main`.
  - [ ] T5: TBD, covering AC6 and AC7. The publish happens on GitHub Actions and npmjs.com, which
        unit tests can't reach, and manual GitHub checks weren't selected. So far, the only evidence
        planned is the release workflow's run for the pre-release tag.
- [ ] F6: Create `test/fixtures/` with a README recording the convention for committed and built
      fixtures, and add an oversized-file builder that returns a readable stream of a requested byte
      length, generated lazily so the file is never held whole in memory or written to disk.
  - [ ] T6: Unit test with Vitest covering AC8 and AC9: import the builder from the fixtures folder,
        consume a multi-megabyte stream, count its bytes and assert the exact requested length.
- [ ] F7: Add a decompression-bomb builder to `test/fixtures/` that builds, in memory, a ZIP archive
      with a requested number of entries, each expanding to a requested size of highly compressible
      content (ZIP writer TBD).
  - [ ] T7: Unit test with Vitest covering AC10: build a bomb small enough to run quickly in CI, read
        its entry count, decompress each entry as a stream counting bytes without keeping them, and
        assert the entry count, the uncompressed size and the minimum compression ratio.
- [ ] D1 (docs, no test task): in `specs/tech-stack.md` and `specs/tech-stack_es.md`, replace the
      TBDs for the minimum Node.js version, module format, build tool and registry with this phase's
      decisions, and the "publico" wording with the public npm registry (npmjs.com). In
      `specs/roadmap.md` and `specs/roadmap_es.md`, change "the private registry" in the Phase 0 and
      Phase 8 lines to the public npm registry. Wording only; no Phase 8 work.

## Dependencies and order

- F1 → F2 → F3: the CI jobs call the npm scripts from F1 and F2.
- F3's workflow runs on the implementation PR itself, so that PR is the first one its checks gate.
- F4's remaining settings after F3's checks have reported at least once, because GitHub offers a
  check as required only after it has run, and once the owner settles who approves.
- F5 after F1 (it needs a build) and once the npm package name, account and publish credential are
  settled. The pre-release tag goes on a commit that is already on `main`.
- F6 and F7 after F2 (they need Vitest); they don't depend on F3 to F5.
- D1 last, once F1 and F5 have fixed the final values.

## Risks

- **Public can't be taken back.** The repository is already public, so its whole history is
  visible, and npm limits unpublishing. Publish only a pre-release in this phase.
- **Approvals.** The ruleset requires 0 approvals, so nothing enforces the one approving review in
  `tech-stack.md` yet, and requiring one with a single collaborator would block every pull request
  until the approver TBD is settled.
- **The coverage gate passes trivially at first.** While `src/` holds only a placeholder, there are
  no statements to measure and the gate reports 100%, so a misconfigured gate (a wrong include path,
  for example) would go unnoticed until Phase 1. T2 asserts the configuration to catch that.
- **The `engines` floor isn't exercised.** CI runs only the active LTS line, so code that needs a
  newer Node.js than the declared floor could pass (a version matrix wasn't selected).
- **ESM-only on CommonJS sites.** They rely on Node.js's `require()` of ES modules, which fails if
  the package or a dependency uses top-level `await`, and on tooling that supports it.
- **A pre-release becoming `latest`.** Publishing a pre-release without an explicit dist-tag can make
  npm install it by default; F5 always sets one for pre-release versions.
- **Required check names.** Required checks match job names, so renaming a job in `ci.yml` leaves
  the old check pending and blocks every merge. Keep job names stable.
- **Hostile fixtures in the published package.** Malicious samples must never ship to sites: `files`
  limits the package to `dist/`, `tsconfig.json` compiles only `src/`, and T1 asserts the allowlist.
- **Antivirus on developer machines.** Endpoint antivirus may flag or quarantine hostile fixtures;
  the builders work in memory instead of writing files to disk.
