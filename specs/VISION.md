# Vision: labs-upload-files

## Problem

Every corporate website that needs to receive files from its end users solves uploading on its own: the team starts from scratch or copies code from another project without being able to verify that it follows security best practices.

The validations that are usually implemented, such as checking the file name's extension or the type the browser declares, are easy to fool, because both values are controlled by whoever sends the file.

- **Risk to the infrastructure:** disguised files, documents that expand disproportionately when decompressed, or abusive uploads (very large or very slow) can exhaust or compromise the servers.
- **Risk to whoever opens the file:** a document can carry macros, code or references to external resources that run or leak information when it is opened. Other tools (viewers, word processors, automated data processes) and people open files that nobody validated.

## Who it is for

- **Developer** (primary): integrates document uploads into a corporate website. Needs to do it in a faster, reusable way, with the guarantee that security best practices are followed, while adjusting the configurable values of those practices to each use case, such as the accepted document types, the maximum sizes or the upload times.
- **End user** (affected): the person a site lets upload documents, in whatever role that site gives them (candidate, customer, supplier); the library neither knows nor depends on that role. Needs a legitimate document to be accepted and, when one is rejected, a reason the site can show them.
- **Whoever opens an accepted file** (affected): the people and tools (viewers, word processors, automated data processes) that open the stored documents. Needs every file they open to carry no active content, without having to validate it.

When the convenience of the developer or the end user conflicts with protecting the server and whoever opens a file, protection wins: no parameterization disables a security validation, and a legitimate `.docm` is still rejected.

## Initial scope

The initial scope covers only text documents: PDF, DOCX and ODT. They are a frequent use case on corporate sites (résumés, supporting documents, forms) and their best-known risks can be detected by analyzing the file itself, without depending on external services.

Other file types, such as images, spreadsheets or presentations, will be considered later, each with the validations and parameters specific to its format.

## Terms

- **Use case**: each time a developer is asked to let a corporate website's end users upload documents. A single site can have more than one; for example, one for résumés and another for supporting documents.
- **Sender**: whoever submits a file to a site that uses the library: an end user, or anyone posing as one. Everything the sender controls (the content, the name, the declared type and size, the pace of the upload) is untrusted.
- **Supported document**: a PDF (`.pdf`), Word (`.docx`) or OpenDocument Text (`.odt`, the format of LibreOffice and other open word processors) file. These are the only types that can be accepted in the initial scope.
- **Real type**: the type deduced from the file's content, not from its name or from what the sender declares.
- **Active content**: what runs or loads by itself when a document is opened: executable code (such as JavaScript), automatic actions or actions that launch programs, macros, embedded objects from other applications, and external resources that load by themselves (remote templates, images or frames). A hyperlink that the reader must click is not active content.
- **Security validation**: each security best practice that is checked on a file, such as verifying its real type, limiting its size, controlling its name or rejecting active content. They all come built in: nobody has to define them, they always apply in every use case, and none can be disabled.
- **Parameter**: a configurable value of a security validation, such as the maximum size of a PDF or the maximum compression ratio of a DOCX. Every value that can vary between use cases is a parameter, and the developer changes it without modifying the library's code.
- **Parameterization**: the set of parameters the developer configures for a use case, organized by security validation and, when the value depends on the format, by document type:
  - **File type**: which supported documents it accepts.
  - **Size and time**: the maximum size of each type, the maximum time without receiving data, and the maximum total time of an upload.
  - **Decompression** (DOCX and ODT): the maximum number of entries, the maximum uncompressed size, and the maximum compression ratio.
  - **Analysis**: the maximum time and memory to analyze a file.
  - **Storage**: the destination where accepted files are stored.
- **Cryptographic hash**: a value computed from a file's exact bytes that changes if a single one of them changes; it makes it possible to check later that the file was not modified.

## Desired outcome

Developers reuse the same library on every site to receive documents, without starting from scratch: security best practices come built in and always apply, and each use case only adjusts its parameters, without modifying the library's code. Every accepted file is really of the type it claims to be, carries no active content, respects the parameterization of its use case, and is stored without its name or its content being able to affect the server.

## What users must be able to do

- **Developer** can incorporate the library into their site to receive documents in a use case, without implementing any security validation from scratch.
- **Developer** can configure their own parameterization for each use case of their site.
- **Developer** can change any parameter without modifying the library's code.
- **Developer** knows which parameter to fix when a parameterization is not valid; meanwhile, that use case accepts no files.
- **Developer** knows, for each file, whether it was accepted or rejected.
- **Developer** receives, for each rejected file, a standardized reason (for example, type not allowed, size exceeded or active content) that lets them inform the end user without exposing internal details.
- **Developer** receives, for each accepted file, an identifier, the normalized original name and the cryptographic hash of its content.
- **Developer** can review the log of every file accepted or rejected on their site, with its result, its reason and the use case.

## How we will know it works

### Integration

- A developer integrates document uploads for a new use case without implementing any security validation from scratch. To be defined: maximum number of days to achieve it.
- A developer incorporates the library without installing or operating additional services or infrastructure (antivirus, queues or cloud storage): every validation is resolved by analyzing the file within the site itself.

### Parameterization

- A file of a type that its use case's parameterization does not accept is rejected, even if it is a supported document.
- A file that exceeds the maximum size configured for its type is rejected, even if it does not exceed that of another type the same use case accepts.
- If two use cases on the same site accept different types or sizes, each file is validated with the parameterization of its own use case.
- When a developer changes a parameter, without modifying the library's code, the following uploads of that use case are validated with the new value.
- A parameterization that accepts a type that is not a supported document, or that has a negative or unlimited limit, is not applied: its use case accepts no files and the developer knows which parameter to fix.
- No parameterization disables a security validation: with any valid parameterization, a file with active content, an encrypted file, or a file whose real type is not a supported document is rejected.

### File type

- A file whose real type is not a supported document is rejected, even if its extension is (for example, an executable renamed to `.pdf`).
- A file whose extension, type declared by the sender and real type do not match is rejected.
- A file that is valid as two formats at once (a polyglot, for example PDF and ZIP) is rejected.
- A `.docx` or `.odt` that does not have the complete structure of its format is rejected.
- An encrypted or password-protected document is rejected, because its content cannot be inspected.

### Size and time

- A file that exceeds the configured maximum size is rejected as soon as it exceeds it, without receiving it in full, even if the sender declares a smaller size.
- An upload that stops sending data for longer than the configured maximum time is interrupted and rejected.
- An upload that does not finish within the configured maximum total time is interrupted and rejected.

### File name

- An accepted file is stored under a generated name that does not depend on the original name; the original name is only kept as data.
- Two uploads with the same original name produce two different files; neither overwrites the other.
- No original name, however malicious (with relative or absolute paths), causes a file to be stored outside its destination.
- A file whose original name contains control characters or invisible format characters (null byte, text direction override, zero width) is rejected.
- The original name is kept normalized: two names that look the same but use different Unicode characters are recorded the same.

### Content

- A PDF with JavaScript, automatic actions or actions that launch programs, or content obfuscated to hide them, is rejected.
- A `.docx` or `.odt` with macros, embedded objects from other applications or external resources that load by themselves is rejected.
- A document with hyperlinks that the reader must click, and no active content, is accepted.
- A `.docx` or `.odt` whose XML tries to load external entities (references to files or addresses outside the document) is rejected without resolving them.
- A `.docx` or `.odt` that, when decompressed, exceeds the configured limits on number of entries, total size or compression ratio is rejected without being fully decompressed.
- A `.docx` or `.odt` with entries whose paths lead outside the package, or with symbolic links, is rejected.
- A file whose analysis exceeds the configured maximum time or memory is rejected, and the other uploads keep being served normally.

### Reject by default

- If a validation cannot be completed (because of an unexpected error or a file that cannot be analyzed), the file is rejected.
- A file only becomes available at its destination after passing every validation; a rejected file never becomes available.

### Result and log

- The reason for each rejection belongs to a standardized list and does not reveal internal details (for example, server paths or analysis error messages).
- Two accepted files never receive the same identifier.
- The cryptographic hash of an accepted file corresponds exactly to the bytes that were received and stored.
- Every accepted or rejected file is logged with its result, its reason and the use case.

## Constraints

- It is delivered as a library that each site incorporates into its own code, not as a separate service that has to be deployed and operated. Source: decision of the project owner, December 2026.

## Out of scope

- Downloading, replacing or deleting files (later: this vision starts with uploading).
- Scanning files with antivirus or quarantining them with states (later: they require an antivirus service and tracking each file's state between steps; meanwhile, no file becomes available until it passes every validation).
- Verifying a file's cryptographic hash before each use (later: it comes with downloading; the initial scope already computes and delivers the hash).
- Applying per-end-user quotas, in number of files and bytes per time period (later: they require identifying the end user and keeping counters between uploads).
- Cleaning documents by rebuilding them without active content (later: the initial scope rejects, it does not repair).
- Accepting `.doc`, `.docm` or `.rtf` (they allow macros or embedded objects in formats that are harder to inspect; the end user can save them as DOCX or PDF).
- Accepting Apple Pages files, `.pages` (later: its internal format is not publicly documented, so it cannot be guaranteed to carry no active content; Pages exports to DOCX and PDF).
- Accepting images, SVG, CSV, spreadsheets, presentations or generic archives (later: the protections specific to those formats, such as limiting pixels, removing location metadata, serving SVG in isolation or neutralizing formulas, will come with them).
- Enabling or disabling security validations (they all always apply; the parameterization only adjusts their values).
- Defining rules or reviewing logs from a central place for all projects (best practices already come built in; each site configures its own parameterization and reviews its own log).
- Providing interface components for the website, such as file pickers or upload screens; each site builds its own interface (later: a reusable component could unify the end user's experience, which today differs from one site to another).
- Showing files or names to the end user (a site that shows the original name must treat it as untrusted text).
- Processing or transforming file content: optical character recognition (OCR), data extraction, format conversion, thumbnails or compression (each site that uses the library is responsible for it).
- Working as a document management system: search, file versioning, approval flows or business metadata.
- Authenticating or authorizing end users (the site that uses the library does it).
- Replacing the security reviews of the rest of the site (the library only covers document uploads).

## Open questions

- Does each parameter have a default value that applies if the developer does not configure it, or must the developer configure them all? If there are default values, to be defined which ones (maximum size per type, upload times, decompression and analysis limits).
- Are there maximum values that no parameterization can exceed (for example, for size or compression ratio), or can the developer set any valid value?
- When a security validation is fixed or added, how and how quickly must sites that already use the library receive the change?
- What is the list of standardized rejection reasons, and what additional detail of each rejection stays only in the log?
- Are rejected files kept for later analysis, or discarded? How long is the log kept?
- Are PDFs with embedded file attachments or with forms rejected?
- To be defined: maximum number of days for a developer to integrate document uploads for a new use case.
