# Tech Stack

VISION.md names no technology. Every choice below was decided while writing this file, except the
constraints marked as coming from `specs/VISION.md`. Items marked `TBD` are still undecided.

Constraints from VISION.md that bind these choices:

- The product is a **library each site incorporates into its own code**, not a service that has to
  be deployed and operated (VISION.md › Constraints).
- Incorporating it must not require installing or operating additional services or infrastructure:
  no antivirus engine, no queues, no cloud storage (VISION.md › How we will know it works ›
  Integration).
- Every security validation is resolved by analyzing the file **within the site itself**, so no
  validation may call an external service or fetch a network resource.

## Core

| Layer | Choice | Notes |
|-------|--------|-------|
| Language | TypeScript, strict mode | Chosen because the corporate sites that embed the library are TypeScript/Node.js. |
| Runtime | Node.js, active LTS | Minimum supported version: `TBD` — must be pinned in `engines` during Phase 0. |
| Framework | None | The core is framework-agnostic: no dependency on any web framework. Adapters (upload handler or middleware for a specific framework) are deferred past v1. |
| Packaging | publico npm package | Module format (ESM only, or dual ESM + CommonJS): `TBD` — depends on what the consuming sites can import. Build tool: `TBD` — `tsc` emitting JavaScript plus type declarations is the minimal option. |
| Configuration | Parameterization passed in code | The site builds a validator per use case and passes that use case's parameterization object; the library stores no configuration of its own. Satisfies "change any parameter without modifying the library's code". |
| Data — accepted files | Local filesystem | The destination is a parameter of each use case. No object storage and no storage abstraction in v1. |
| Data — audit log | The host application's logger | The library emits each accepted or rejected file through the logging the site already uses, so the site reviews it where it reviews its other logs. No database. |
| Hosting | None (library) | Nothing is deployed or operated. The only infrastructure is the package registry below. |
| Distribution | publico/personal package registry | Sites depend on a published version. Which registry (GitHub Packages, Azure Artifacts, self-hosted): `TBD`. |

## Testing

- **Unit:** Vitest. Native TypeScript and ESM, built-in v8 coverage.
- **Integration / E2E:** integration tests drive the library's public API end to end, feeding whole
  files through validation to storage. A minimal HTTP server test covers what only a real upload
  can show: rejecting a file as soon as it exceeds its maximum size without receiving the rest,
  the maximum idle time, and the maximum total upload time.
- **Hostile-file corpus:** benign samples and small malicious samples (executable renamed to
  `.pdf`, PDF/ZIP polyglot, DOCX with an external entity, name with a bidirectional override,
  encrypted document) are committed as fixtures. Files too large to commit — oversized uploads and
  decompression bombs — are built at test time by fixture builders.
- **Coverage:**
  - Every security validation has tests that submit hostile files and assert rejection with the
    expected standardized reason, **and** tests showing that legitimate documents of each supported
    type pass it, including a document whose only links the reader must click.
  - Every `specs/VISION.md` › "How we will know it works" criterion that a feature implements is
    covered by at least one automated test.
  - 90% line **and** branch coverage on the core, enforced in CI: the job fails below it.
- **Lint and format:** ESLint and Prettier, both checked in CI.

## CI/CD

- **Platform:** GitHub Actions.
- **Pipeline on every pull request to `main`:**
  1. Lint and format check (ESLint, Prettier).
  2. Type check (`tsc --noEmit`) and package build.
  3. Unit and integration tests in Vitest, failing below the 90% coverage gate.
  4. Dependency vulnerability audit.
- **Release pipeline:** a separate workflow triggered by pushing a `v*` version tag builds the
  package and publishes it to the publico registry. Pushing the tag is the manual act; publishing
  is automatic from there.
- **Triggers:** pull requests targeting `main` (the full pipeline) and `v*` tags (publish). Nothing
  runs on pushes to a feature branch, and nothing beyond publishing runs on `main` after a merge.

## Git workflow

- `main` is protected; never commit directly to it. Every change reaches `main` through a pull
  request.
- **Branches:** `<type>/<ID>-<slug>`, for example `feat/FR-001-create-vision`. Types: `feat`,
  `fix`, `docs`, `chore`. `<ID>` is the requirement or issue identifier. Branches are cut from
  `main` and are short-lived.
- **Pull requests:** target `main`, and may be merged only when
  - every required CI check passes, and
  - at least one approving review is in place.
- **Merge strategy:** rebase and merge — the branch's commits are replayed onto `main` with no
  merge commit.
- **After merge:** the branch is deleted.
