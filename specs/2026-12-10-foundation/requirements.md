# Phase 0: Foundation: Requirements

Roadmap: Phase 0 in `specs/roadmap.md`
Mission link: the developer (the primary user in `specs/mission.md`) and the success criteria
"Integration without reimplementation" and "No extra infrastructure": the library reaches a site as a
published package that the site adds to its own code (`specs/VISION.md` › Constraints). This phase
also builds the test gates and hostile-file builders that later phases use to prove "Every upload is
bounded" and the other success criteria.

## Goal

An empty but releasable package with tests and CI in place: an ESM-only TypeScript package that
builds, is checked on every pull request to `main` and publishes a pre-release to npmjs.com from a
tag, plus fixture builders that let later phases test against oversized files and decompression
bombs.

## User stories

- As a developer, I want to install the library from the public npm registry as an ES module, so
  that I can add it to my site's own code without deploying or operating any service.
- As a developer, I want the package to declare the minimum Node.js version it supports, so that I
  know before installing whether my site can load it, including from CommonJS code.
- As a developer, I want every change to the library to pass lint, format, type check, build, tests
  with 90% line and branch coverage, and a dependency audit before it reaches `main`, so that each
  published version keeps the security guarantees I rely on.
- As a developer, I want the library's tests to run against real oversized files and decompression
  bombs built at test time, so that the size and decompression limits I will rely on are proven
  against hostile input.

## Acceptance criteria

- [ ] AC1: From a clean checkout, `npm ci` followed by the build script compiles `src/` with plain
      `tsc`, in TypeScript strict mode, into ES module JavaScript and `.d.ts` type declarations.
- [ ] AC2: `package.json` declares an ESM-only package: `"type": "module"`, an `exports` entry for
      the built JavaScript and its types, and an `engines.node` floor of 22.12 or later.
- [ ] AC3: npm scripts run ESLint, the Prettier check, `tsc --noEmit` and Vitest, and all of them
      pass on the scaffold. Vitest measures v8 coverage over `src/` and fails the run when line or
      branch coverage is below 90%.
- [ ] AC4: A GitHub Actions workflow runs four checks on every pull request that targets `main`:
      lint and format, type check and build, Vitest with the coverage gate, and the dependency
      vulnerability audit. It doesn't run on pushes to any branch, `main` included.
- [ ] AC5: `main` is protected. Direct pushes, force pushes included, are rejected. A pull request
      merges only after all four checks pass and one approving review is in place, so any failing
      check blocks the merge. Merging is rebase-only, and the head branch is deleted after the
      merge.
- [ ] AC6: Pushing a `v*` tag runs a separate release workflow that builds the package and publishes
      that version to npmjs.com. Nothing else triggers it.
- [ ] AC7: A pre-release version, published by the release workflow, is available on npmjs.com.
- [ ] AC8: The fixture builders live in a committed fixtures folder whose README records the
      convention from `tech-stack.md`: small benign and malicious samples are committed there, and
      files too large to commit are built at test time. The folder is never part of the build or of
      the published package.
- [ ] AC9: Inside a Vitest test, the oversized-file builder generates a stream of the requested size
      at test time without writing anything to the repository, and the test confirms the stream
      yields exactly that many bytes.
- [ ] AC10: Inside a Vitest test, the decompression-bomb builder generates, in memory at test time, a
      ZIP archive with the requested number of entries, each expanding to the requested
      uncompressed size. The test confirms the entry count and the uncompressed size, counting bytes
      while it decompresses as a stream without keeping the output, and that the uncompressed size
      divided by the archive size reaches the minimum compression ratio the test sets.

## Key decisions

- Repository visibility and registry: a public repository and a public package on the npm registry,
  npmjs.com (user decision). This settles the conflict between `tech-stack.md` ("publico npm
  package") and `roadmap.md` ("the private registry"). It also makes branch protection possible:
  while the repository was private, GitHub refused it with "Upgrade to GitHub Pro or make this
  repository public to enable this feature." The owner made the repository public on 2026-12-10.
- Module format: ESM-only (user decision). CommonJS sites on Node.js 22.12 or later can still
  `require()` the package, as long as neither it nor its dependencies use top-level `await`.
- Build tool: plain `tsc`, emitting JavaScript and type declarations (user decision, chosen together
  with ESM-only; `tech-stack.md` calls it "the minimal option").
- Minimum Node.js version: an `engines.node` floor of 22.12 or later, the first Node.js 22 release
  where CommonJS can `require()` an ES module. This follows from the ESM-only decision; the exact
  floor is TBD.
- Scope: all five Phase 0 deliverables as `roadmap.md` writes them. Branch protection also applies
  the rebase-only merging and branch deletion after merge from `tech-stack.md` › Git workflow (user
  decision).
- Validation: Vitest unit tests are the only test level this spec requires (user decision). There is
  no pack-and-install integration test, no manual GitHub check and no CI Node.js version matrix.
- CI runtime: the active Node.js LTS line (`tech-stack.md` › Core › Runtime).
- Package manager: the npm CLI (default: `tech-stack.md` names none, and npm ships with Node.js).

## In scope

- Package scaffold: a `package.json` with ESM-only `exports`, `engines.node` and published files
  limited to the build output; a strict `tsconfig.json`; a plain `tsc` build; and a placeholder
  entry point with no validation logic.
- ESLint, Prettier and Vitest (v8 coverage with 90% line and branch thresholds on `src/`), run from
  npm scripts.
- A GitHub Actions CI workflow on pull requests to `main`, with the four checks from
  `tech-stack.md`.
- Repository settings, done by the owner. Already done on 2026-12-10: the repository is public, and
  the ruleset `main_branch_protecting` on `main` blocks deletion and force pushes, requires a pull
  request and allows only rebase merges. Still to do: require the four checks, set the approving
  review that the approver TBD settles, and delete head branches after merge.
- A release workflow on `v*` tags that publishes to npmjs.com, and one pre-release published through
  it.
- A committed fixtures folder with an oversized-file builder, a decompression-bomb builder and their
  unit tests.
- Constitution update: close the TBDs for the minimum Node.js version, module format, build tool and
  registry in `tech-stack.md`, and replace the "publico" and "private registry" wording with the
  public npm registry in `tech-stack.md`, `roadmap.md` and their Spanish mirrors (wording only).

## Out of scope

- Validation logic, the public validator API and its parameterization (Phase 1 onward).
- Hostile-file samples (an executable renamed to `.pdf`, a PDF/ZIP polyglot, a DOCX with an external
  entity, a name with a bidirectional override, an encrypted document): each arrives with the phase
  whose validation uses it.
- Format-specific builder variants, such as an oversized file that starts like a PDF or a bomb that
  misstates its sizes: Phases 1 and 5 add them when they need them.
- The minimal HTTP server test harness (Phase 3).
- A pack-and-install integration test, manual GitHub checks and a CI Node.js version matrix (not
  selected for this spec).
- Web-framework adapters (after v1).
- The integration guide, release hardening and `v1.0.0` (Phase 8), and any publish other than this
  phase's pre-release.

## Open questions

- TBD: How AC4 to AC7 are shown to hold. Unit tests can't reach GitHub Actions, repository settings
  or npmjs.com, and manual GitHub checks weren't selected; the only evidence planned so far is the
  implementation PR's own CI run and the release workflow's run.
- TBD: Who gives the one approving review. The `main_branch_protecting` ruleset requires 0 approvals
  today, while `tech-stack.md` asks for at least one. albertbolanoss is the only collaborator, and
  GitHub doesn't let the author of a pull request approve it, so requiring one now would block every
  pull request. Options: add a second collaborator with write access, let the owner bypass the
  review for pull requests only, or keep 0 and amend `tech-stack.md` and `roadmap.md`.
- TBD: The exact `engines.node` floor: at least 22.12, or Node.js 24 instead, since LTS support for
  Node.js 22 ends in April 2027.
- TBD: The npm package name and owner: the unscoped `labs-upload-files` (the name in `mission.md`)
  if it is free on npmjs.com, or a scoped name under the owner's npm account.
- TBD: The publish credential for the release workflow: an npm access token stored as a GitHub
  Actions secret, or npm trusted publishing.
- TBD: The pre-release version, and its dist-tag (anything except `latest`).
- TBD: The severity threshold for the dependency audit, and whether dev dependencies count;
  `tech-stack.md` says only "dependency vulnerability audit".
- TBD: The ZIP writer for the bomb builder: Node.js's built-in `zlib` with a minimal ZIP writer (no
  new dependency), or a dev-only ZIP library.
