# Mission

`specs/VISION.md` is the source of truth for what the library does and why. This file distills it;
where the two disagree, VISION.md wins and must be amended first.

## Purpose

labs-upload-files is a library that corporate websites embed to receive documents (PDF, DOCX, ODT)
from their end users. Security best practices come built in and always apply; each use case only
adjusts its parameters, without modifying the library's code. Every accepted file is really of the
type it claims to be, carries no active content, respects its use case's parameterization, and is
stored without its name or its content being able to affect the server.

## Target users

- **Developer** (primary, and the only one who uses the library directly): integrates document
  uploads into a corporate website. Needs to do it in a faster, reusable way, with the guarantee
  that security best practices are followed, while adjusting the configurable values of those
  practices to each use case — the accepted document types, the maximum sizes, the upload times.
- **End user** (affected): the person a site lets upload documents, in whatever role that site
  gives them (candidate, customer, supplier); the library neither knows nor depends on that role.
  Needs a legitimate document to be accepted and, when one is rejected, a reason the site can show
  them.
- **Whoever opens an accepted file** (affected): the people and tools (viewers, word processors,
  automated data processes) that open the stored documents. Needs every file they open to carry no
  active content, without having to validate it.

When the convenience of the developer or the end user conflicts with protecting the server and
whoever opens a file, protection wins: no parameterization disables a security validation, and a
legitimate `.docm` is still rejected.

End users send the documents, but the library exposes nothing to them: the site that embeds it
builds its own interface, shows no file or name that the library returns without treating it as
untrusted text, and authenticates its own users. The library treats every file as coming from a
**sender** (VISION.md › Terms) — an end user, or anyone posing as one — and trusts nothing the
sender controls: the content, the name, the declared type and size, or the pace of the upload.

## Problems we solve

- **Every site solves uploading on its own.** Teams start from scratch or copy code from another
  project, with no way to verify that it follows security best practices.
- **The usual validations are easy to fool.** Checking the extension in the file name, or the type
  the browser declares, proves nothing: both values are controlled by whoever sends the file.
- **Risk to the infrastructure.** Disguised files, documents that expand disproportionately when
  decompressed, and abusive uploads (very large or very slow) can exhaust or compromise the
  servers.
- **Risk to whoever opens the file.** A document can carry macros, code or references to external
  resources that run or leak information when it is opened — and viewers, word processors,
  automated data processes and people all open files that nobody validated.

## Success criteria

Headline outcomes only. `specs/VISION.md` › "How we will know it works" holds the full,
authoritative list, grouped by integration, parameterization, file type, size and time, file name,
content, reject by default, and result and log.

- **Integration without reimplementation.** A developer integrates document uploads for a new use
  case, without implementing any security validation from scratch, in at most **2 hours**.
- **No extra infrastructure.** The library is incorporated without installing or operating
  additional services (antivirus, queues, cloud storage): every validation is resolved by analyzing
  the file within the site itself.
- **Parameters, never switches.** Each file is validated with its own use case's parameterization;
  a changed parameter applies to that use case's following uploads without touching the library's
  code; no parameterization can disable a security validation; and an invalid parameterization
  accepts no files and tells the developer which parameter to fix.
- **The content decides the type.** A file whose real type is not a supported document is rejected
  whatever its name or declared type says — including an executable renamed to `.pdf`, a polyglot,
  an incomplete DOCX or ODT package, and an encrypted document whose content cannot be inspected.
- **No active content reaches storage.** A PDF with JavaScript or automatic or program-launching
  actions, and a DOCX or ODT with macros, embedded objects, external entities or self-loading
  external resources, are rejected; a document whose only links the reader must click is accepted.
- **Every upload is bounded.** Size, idle time, total upload time, decompression and analysis
  limits are enforced while the file is received and analyzed, so an oversized file or a
  decompression bomb is rejected without being received or decompressed in full, and the other
  uploads keep being served normally.
- **Storage cannot be steered by the sender.** Accepted files are stored under a generated name
  inside their destination, no upload overwrites another, and no original name — however malicious
  — puts a file outside its destination.
- **Rejection is the default.** A validation that cannot be completed rejects the file, and a file
  becomes available at its destination only after passing every validation.
- **Every outcome is traceable.** Each file ends accepted or rejected; each rejection carries a
  standardized reason that reveals no internal details; each accepted file gets a unique
  identifier, its normalized original name and the cryptographic hash of the stored bytes; and
  every file, accepted or rejected, is logged with its result, its reason and its use case.

## Non-goals

Headline exclusions only. `specs/VISION.md` › "Out of scope" holds the full list with the reason
for each, and marks which ones are deferred rather than refused.

- **Not a service.** The library is incorporated into each site's own code, not deployed and
  operated separately (VISION.md › Constraints: decision of the project owner, December 2026).
- **Only PDF, DOCX and ODT.** `.doc`, `.docm` and `.rtf` are excluded outright; `.pages`, images,
  SVG, CSV, spreadsheets, presentations and generic archives come later, each with the validations
  and parameters specific to its format.
- **Upload only.** No downloading, replacing or deleting files; no verifying a file's hash before
  each use; no per-end-user quotas.
- **Reject, don't repair.** No cleaning documents by rebuilding them without their active content,
  and no antivirus scanning or quarantine states.
- **No switches, no central control plane.** Security validations cannot be enabled or disabled,
  and there is no central place to define rules or review logs across projects: each site
  configures its own parameterization and reviews its own log.
- **No interface, no content processing.** No file pickers or upload screens, no showing files or
  names to end users, and no OCR, data extraction, format conversion, thumbnails or compression.
- **Not a document management system.** No search, file versioning, approval flows or business
  metadata.
- **Not the site's security or identity layer.** No authenticating or authorizing end users, and no
  replacing the security reviews of the rest of the site.

## Open decisions

- The 2-hour integration target above was decided while writing this file; `specs/VISION.md` still
  records it as "to be defined" and should be updated to match.
- `specs/VISION.md` › "Open questions" lists the product decisions still open: default parameter
  values and whether every parameter must be configured, maximum values that no parameterization
  may exceed, how and how quickly a security fix reaches sites already using the library, the list
  of standardized rejection reasons and what extra detail stays only in the log, retention of
  rejected files and of the log, and whether PDFs with embedded attachments or forms are rejected.
