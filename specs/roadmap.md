# Roadmap

## How work ships

Each item is built on its own `<type>/<ID>-<slug>` branch cut from `main`, opened as a pull request
to `main`, and merged — by rebase, deleting the branch — only after the CI pipeline passes and one
approving review is in place. Nothing is committed directly to `main`. The branch, review and
pipeline rules live in `tech-stack.md`.

The roadmap is undated: phases are ordered by dependency, and VISION.md sets no deadlines. Each
phase leaves `main` working, releasable and green.

## First version (v1)

v1 lets a developer add document uploads to a corporate website, for one or more use cases, in at
most 2 hours and without implementing any security validation. A PDF, DOCX or ODT file is accepted
only when its real type, size, upload time, name, package structure and content pass every built-in
validation; each use case tunes only its own parameters; and every file, accepted or rejected, ends
with a standardized result and a log entry.

## Phase 0: Foundation

Goal: an empty but releasable package with tests and CI in place.

- [ ] Package scaffolding and toolchain: TypeScript strict, package build, `engines` with the
      minimum Node.js version, module format, Vitest, ESLint, Prettier (closes the Node version,
      module format and build tool `TBD`s in `tech-stack.md`)
- [ ] CI pipeline on GitHub Actions for pull requests to `main`: lint and format check, type check
      and build, Vitest suites with the 90% line and branch coverage gate, dependency
      vulnerability audit
- [ ] Branch protection on `main`: no direct commits, required checks, one approving review
- [ ] Release workflow on `v*` tags that builds and publishes to the private registry, and the
      registry chosen (closes the registry `TBD`), verified with a pre-release version
- [ ] Fixture foundation: a committed fixtures folder and builders that generate oversized files
      and decompression bombs at test time

Exit criteria: CI runs on every pull request to `main` and blocks the merge when any check fails; a
tagged pre-release publishes to the private registry; the fixture builders produce an oversized file
and a decompression bomb inside a test.

## Phase 1: One PDF use case, end to end

Goal: a site can accept a PDF upload for one use case and get a result it can act on.

- [ ] Public API: the site builds a validator for a use case from a parameterization object passed
      in code; the parameterization is validated before use, and an invalid one makes its use case
      accept no file and reports which parameter to fix
- [ ] Real type from content: accept only a file whose real type is PDF, and reject one whose
      extension, declared type and real type do not all agree
- [ ] Maximum size enforced on the bytes actually received, rejecting as soon as it is exceeded
      without receiving the rest, whatever size the sender declared
- [ ] Safe storage: a generated name inside the use case's destination, no upload overwriting
      another, stored bytes exactly the bytes received, and nothing available at the destination
      before every validation has passed
- [ ] Result and log: an accepted file returns an identifier, the normalized original name and the
      cryptographic hash of its content; a rejected file returns a standardized reason with no
      internal detail; every file is logged through the host's logger with its result, its reason
      and its use case

Exit criteria: a legitimate PDF is accepted and stored with its identifier, normalized name and
hash; an executable renamed to `.pdf`, an oversized PDF and a file whose declared type disagrees
with its content are each rejected with the expected standardized reason; a validation that cannot
complete rejects the file; all of it covered by tests.

## Phase 2: Original name safety

Goal: nothing a sender puts in a file name can affect where or how a file is stored, or what is
recorded.

- [ ] Reject a file whose original name contains control characters or invisible format characters
      (null byte, bidirectional text override, zero width)
- [ ] Keep the original name only as data, normalized to a single Unicode normalization form, so
      two names that look the same but use different Unicode sequences are recorded identically
- [ ] Tests proving that no original name, however malicious (relative or absolute paths), stores a
      file outside its destination, and that two uploads sharing an original name produce two
      different files with neither overwriting the other

Exit criteria: each hostile-name fixture is rejected with its standardized reason, a name written
two different ways is recorded once, and no test writes a byte outside the destination.

## Phase 3: Bounded uploads in time

Goal: an upload that stalls or drags on is cut off instead of tying up the server.

- [ ] Maximum idle time: an upload that stops sending data for longer than the parameter is
      interrupted and rejected
- [ ] Maximum total upload time: an upload that does not finish within the parameter is interrupted
      and rejected
- [ ] Minimal HTTP server test harness, exercising the two time limits and the early size rejection
      from Phase 1 over a real request

Exit criteria: a stalled upload and an over-long upload are both interrupted and rejected with their
standardized reason over real HTTP, and neither leaves a partial file at the destination.

## Phase 4: A PDF that carries nothing active

Goal: only inert PDFs are accepted, and inspecting one can never exhaust the server.

- [ ] Reject a PDF with JavaScript, with actions that run automatically or launch programs, or with
      content obfuscated to hide them
- [ ] Reject a file that is valid as two formats at once (a polyglot, for example PDF and ZIP), and
      an encrypted or password-protected PDF whose content cannot be inspected
- [ ] Bound the analysis with the maximum time and memory parameters: an analysis over a limit is
      stopped and its file rejected, while the other uploads keep being served normally
- [ ] Accept a PDF whose only links are hyperlinks the reader must click

Exit criteria: every hostile PDF fixture is rejected with the expected standardized reason, a benign
PDF with clickable hyperlinks is accepted, and an analysis that exceeds its limits affects only its
own file.

## Phase 5: DOCX and ODT, structure safely unpacked

Goal: a Word or OpenDocument package is identified and unpacked without trusting anything inside it.

- [ ] Real type from content for DOCX and ODT, rejecting a package that lacks the complete structure
      of its format, and one that is encrypted or password-protected
- [ ] Decompression limits checked while decompressing, on the data actually produced rather than on
      sizes declared inside the package: maximum number of entries, maximum uncompressed size,
      maximum compression ratio
- [ ] Reject a package with entries whose paths lead outside the package, or with symbolic links
- [ ] Parameterization extended with the decompression group, per document type

Exit criteria: a decompression bomb is rejected without ever being fully decompressed; an incomplete
package, an encrypted one, a traversal entry and a symlink entry are each rejected with their
standardized reason; a legitimate DOCX and a legitimate ODT reach content inspection.

## Phase 6: A DOCX or ODT that carries nothing active

Goal: Word and OpenDocument files are accepted only when nothing in them runs or loads by itself.

- [ ] Reject macros, embedded objects from other applications, and external resources that load by
      themselves (remote templates, images, frames)
- [ ] Parse the package's XML without resolving external entities, and reject a document whose XML
      tries to load references to files or addresses outside it, without resolving them
- [ ] Accept a legitimate DOCX and a legitimate ODT, including one whose only links are hyperlinks
      the reader must click

Exit criteria: every hostile DOCX and ODT fixture is rejected with the expected standardized reason,
a benign document of each type is accepted and stored, and no test resolves a reference that points
outside a document.

## Phase 7: Parameterization across use cases

Goal: one site runs several use cases, each validated with its own parameters, and a broken
parameterization fails closed.

- [ ] Complete parameterization surface per use case: accepted types, size and time, decompression
      per type, analysis limits, storage destination
- [ ] Two use cases on the same site with different accepted types or sizes: each file validated
      with the parameterization of its own use case and no other, and a changed parameter applied to
      that use case's following uploads
- [ ] Complete parameterization validation: a parameterization that accepts a type that is not a
      supported document, or that sets a negative or unlimited limit, is not applied — its use case
      accepts no file and the developer learns which parameter to fix
- [ ] Tests proving no valid parameterization disables a security validation: a file with active
      content, an encrypted file and a file whose real type is not a supported document are rejected
      under every parameterization
- [ ] The standardized rejection reason list finalized and documented, including what extra detail
      stays only in the log (answers a VISION.md open question)

Exit criteria: two use cases on one site accept different files from the same input set, an invalid
parameterization accepts nothing and names its faulty parameter, and no parameterization in the test
matrix lets a hostile file through.

## Phase 8: First version release

Goal: v1 shipped.

- [ ] Integration guide: adding a use case in at most 2 hours, with the parameterization reference
      and the rejection reason reference
- [ ] Release hardening: the whole hostile corpus green, the coverage gate met, the dependency audit
      clean, and the published API surface reviewed
- [ ] The VISION.md open questions that v1 depends on answered in VISION.md itself: default
      parameter values and whether every parameter must be configured, maximum values no
      parameterization may exceed, retention of rejected files and of the log, whether PDFs with
      embedded attachments or forms are rejected, and the 2-hour integration target
- [ ] Tag `v1.0.0`, published to the private registry by the release workflow

Exit criteria: a developer who did not build the library integrates a new use case in at most 2
hours using only the guide; `v1.0.0` installs from the private registry; every VISION.md "How we
will know it works" criterion in v1's scope is covered by a passing test.

## Beyond the first version

Deferred in VISION.md › Out of scope as "later", with no phases yet:

- Downloading, replacing or deleting files
- Verifying a file's cryptographic hash before each use
- Antivirus scanning and quarantine states
- Per-end-user quotas, in number of files and bytes per time period
- Cleaning documents by rebuilding them without their active content
- More types, each with the validations and parameters specific to its format: images, SVG, CSV,
  spreadsheets, presentations, generic archives, and Apple Pages (`.pages`)
- Reusable interface components for sites, such as a file picker or an upload screen
- Web-framework adapters for the library (deferred in `tech-stack.md`)
