# Vision: labs-upload-files

## Problem

Every corporate website that needs to receive files from its end users solves uploading on its own: the team starts from scratch or copies code from another project without being able to verify that it follows security best practices. Each site also builds its own upload interface, so end users find different behaviors and messages from one site to another.

The validations that are usually implemented, such as checking the file name's extension or the type the browser declares, are easy to fool, because both values are controlled by whoever sends the file. Checks done only in the browser are just as easy to skip.

- **Risk to the infrastructure:** disguised files, files that expand disproportionately when decompressed or decoded, or abusive uploads (very large, very slow or very frequent) can exhaust or compromise the servers.
- **Risk to whoever opens the file:** a file can carry macros, code, formulas or references to external resources that run or leak information when it is opened. Other tools (viewers, office suites, browsers, automated data processes) and people open files that nobody validated.

## Who it is for

- **Developer** (primary): integrates file uploads into a corporate website whose interface is built with React and whose server runs on Node.js. Needs to do it in a faster, reusable way, with the guarantee that security best practices are followed, while adjusting the configurable values of those practices to each use case, such as the accepted file types, the maximum sizes, the fragment size or the upload times.
- **End user** (affected): the person a site lets upload files, in whatever role that site gives them (candidate, customer, supplier); the library neither knows nor depends on that role. Needs a legitimate file to be accepted, to know early when a file will not be, to follow the progress of the upload, and to get a reason they understand when a file is rejected.
- **Whoever opens an accepted file** (affected): the people and tools (viewers, office suites, browsers, automated data processes) that open the stored files. Needs every file they open to carry no active content, without having to validate it.

When the convenience of the developer or the end user conflicts with protecting the server and whoever opens a file, protection wins: no parameterization disables a security validation or goes beyond the library's ceilings, and a legitimate `.docm` is still rejected.

## Scope

The library covers the whole life of a file that end users upload to a corporate website: selecting and sending it from the site's interface, validating it, storing it, delivering it, replacing it and deleting it.

It supports the following file types, grouped into families whose files are validated the same way:

| Family | Extensions |
|--------|------------|
| Images | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp` |
| PDF | `.pdf` |
| Office Open XML | `.docx`, `.xlsx`, `.pptx` |
| OpenDocument | `.odt`, `.ods`, `.odp` |
| Plain text | `.txt`, `.log` |
| Structured data | `.csv`, `.tsv`, `.json`, `.xml` |
| Audio | `.mp3`, `.wav`, `.ogg`, `.m4a` |
| Video | `.mp4`, `.mov`, `.webm` |
| Archives | `.zip` |

Any other extension is rejected; the ones that were evaluated and discarded are listed, with their reasons, in Out of scope. This vision sets the complete scope; the order in which the families and capabilities are built belongs to the roadmap.

## Terms

- **Use case**: each time a developer is asked to let a corporate website's end users upload files. A single site can have more than one; for example, one for résumés and another for supporting documents.
- **Sender**: whoever submits a file to a site that uses the library: an end user, or anyone posing as one. Everything the sender controls (the content, the name, the declared type and size, the pace of the upload, and the browser itself, component included) is untrusted.
- **Component**: the React part of the library that the site places in its interface. It gives the end user the upload experience and early warnings, but it decides nothing: the server part checks everything again.
- **Server part**: the part of the library that runs on the site's Node.js server. It applies every security validation and stores, delivers, replaces and deletes files.
- **Supported type**: a file with one of the extensions listed in Scope. These are the only types that can be accepted.
- **Family**: a group of supported types whose files are validated the same way, such as images or audio.
- **Extension**: the type that the file's name indicates, read following best practices: only the last extension counts (`cv.pdf.exe` is an `.exe`), and upper and lower case are not distinguished.
- **Real type**: the type deduced from the file's content following security best practices (its signature and its internal structure), never from its name or from what the sender declares.
- **Fragment**: each piece into which a file is split to send it. The server part puts the pieces back together and validates the file as a whole.
- **Active content**: what runs or loads by itself when a file is opened: executable code (such as JavaScript in a PDF), automatic actions or actions that launch programs, macros, embedded objects from other applications, external resources or data connections that load by themselves (remote templates, images, frames or data), and, in CSV and TSV files, which are plain data, any cell that a spreadsheet would run as a formula. A hyperlink that the reader must click is not active content, unless its address runs code (such as `javascript:` or `data:`).
- **Security validation**: each security best practice that is checked on a file, such as verifying its real type, limiting its size, controlling its name or rejecting active content. They all come built in: nobody has to define them, they always apply in every use case, and none can be disabled.
- **Parameter**: a configurable value of a security validation, such as the maximum size of a PDF or the maximum compression ratio of an archive. Every value that can vary between use cases is a parameter, and the developer changes it without modifying the library's code. Every parameter except the accepted types has a secure, recommended default, which applies when the developer does not configure it. Every limit also has a ceiling set by the library that no parameterization can exceed.
- **Parameterization**: the set of parameters of a use case. The developer defines it once; the component only uses it to warn early, and the server part is the one that applies it. It is organized by security validation and, when the value depends on the format, by family or type:
  - **File type**: which supported types it accepts. It has no default: until the developer declares them, the use case accepts no files.
  - **Quantity**: the maximum number of files per submission.
  - **Size and time**: the maximum size of each type, the maximum time without receiving data, and the maximum total time of an upload.
  - **Fragments**: the fragment size, whether an interrupted upload resumes where it stopped or starts over (by default it starts over), and how long the parts of an interrupted upload are kept.
  - **Decompression** (Office Open XML, OpenDocument and archives): the maximum number of entries, the maximum uncompressed size, the maximum compression ratio and, for archives, the maximum nesting depth.
  - **Dimensions and duration** (images, audio and video): the maximum number of pixels and the maximum duration.
  - **Links** (PDF): whether a PDF may contain links that lead outside the document, to web or email addresses. By default it may not; links to other pages of the same document are not affected.
  - **Analysis**: the maximum time and memory to analyze a file.
  - **Quotas**: the maximum number of files and bytes that one end user can upload in a period. The site tells the server part who the end user is; the library does not authenticate them.
  - **Storage**: the destination where accepted files are stored.
- **Cryptographic hash**: a value computed from a file's exact bytes that changes if a single one of them changes; it makes it possible to check later that the file was not modified.

## Desired outcome

Developers reuse the same library on every React and Node.js site to receive files, without starting from scratch: they place the component in the interface and the server part on the server, security best practices come built in and always apply, and each use case only declares its accepted types and adjusts the parameters that differ from the secure defaults, without modifying the library's code. End users find the same upload experience on every site. Every accepted file is really of the type its extension indicates, carries no active content, respects the parameterization of its use case, is stored exactly as it was received without its name or its content being able to affect the server, and is only delivered while it remains intact.

## What users must be able to do

- **Developer** can incorporate the library into their site, component and server part, to receive files in a use case without implementing any security validation from scratch.
- **Developer** can configure their own parameterization for each use case of their site, declaring only the accepted types and the parameters that differ from the defaults.
- **Developer** can change any parameter without modifying the library's code.
- **Developer** can adapt the component's look and texts to their site without modifying the library's code.
- **Developer** knows which parameter to fix when a parameterization is not valid; meanwhile, that use case accepts no files.
- **Developer** knows, for each file, whether it was accepted or rejected.
- **Developer** receives, for each rejected file, a standardized reason (for example, type not allowed, size exceeded or active content) that lets them inform the end user without exposing internal details.
- **Developer** receives, for each accepted file, an identifier, the normalized original name and the cryptographic hash of its content.
- **Developer** can deliver, replace and delete an accepted file through the server part, once their site has decided who is allowed to do it.
- **Developer** can review the log of every upload, delivery, replacement and deletion on their site, with its result, its reason and the use case.
- **End user** can select one or more files, by dragging and dropping them or with a file picker, and send them.
- **End user** is warned before sending a file whose extension or size the use case does not accept.
- **End user** can follow the progress of each upload and cancel it.
- **End user** can resume an interrupted upload where it stopped, when the use case allows it.
- **End user** receives, for each rejected file, a reason they understand.

## How we will know it works

### Integration

- A developer integrates file uploads for a new use case without implementing any security validation from scratch. To be defined: maximum number of days to achieve it.
- A developer incorporates the library without installing or operating additional services or infrastructure (antivirus, queues or cloud storage): every validation is resolved by analyzing the file within the site itself.
- A use case that only declares its accepted types works, with the secure default of every other parameter.

### Component and server part

- A file sent directly to the server, without going through the component, is validated exactly like one sent with it.
- Nothing the sender sends, including a modified component, changes the parameterization that the server part applies.
- The component warns about a file whose extension or size its use case does not accept before sending it, using the same parameterization that the server part applies.
- The component shows original names only as plain text: a name that contains HTML or code is displayed literally and never runs.
- The developer changes the component's look and texts without modifying the library's code.

### Parameterization

- A file of a type that its use case's parameterization does not accept is rejected, even if it is a supported type.
- A file that exceeds the maximum size configured for its type is rejected, even if it does not exceed that of another type the same use case accepts.
- If two use cases on the same site accept different types or sizes, each file is validated with the parameterization of its own use case.
- When a developer changes a parameter, without modifying the library's code, the following uploads of that use case are validated with the new value.
- A use case that does not declare its accepted types accepts no files, and the developer knows they must declare them.
- A parameterization that accepts a type that is not supported, or that has a negative, unlimited or above-ceiling value, is not applied: its use case accepts no files and the developer knows which parameter to fix.
- No parameterization disables a security validation: with any valid parameterization, a file with active content, an encrypted file, or a file whose real type is not a supported type is rejected.

### File type

- A file whose real type does not match its extension is rejected (for example, an executable renamed to `.pdf`, or a PNG image renamed to `.jpg`).
- A file without an extension is rejected, and only the extension that counts is checked: `cv.pdf.exe` is treated as an `.exe`.
- The type that the sender declares never decides whether a file is accepted.
- A file that is valid as two unrelated formats at once (a polyglot, such as a PDF that is also a ZIP, or an image with an archive appended) is rejected. A format built on another is not a polyglot: a DOCX is a ZIP package, and a CSV file is also plain text.
- A file that does not have the complete, valid structure of its format is rejected (for example, a truncated image or a DOCX that is missing required parts).
- A plain text or structured data file that contains binary data, control characters other than tabs and line breaks, or text in an encoding that is not accepted is rejected.
- A JSON, XML, CSV or TSV file whose content is not valid in its format is rejected.
- An encrypted or password-protected file, or an archive with an encrypted entry, is rejected, because its content cannot be inspected.

### Size and time

- A file that exceeds the configured maximum size is rejected as soon as it exceeds it, without receiving it in full, even if the sender declares a smaller size.
- An upload that stops sending data for longer than the configured maximum time is interrupted and rejected.
- An upload that does not finish within the configured maximum total time is interrupted and rejected.
- A submission with more files than the configured maximum is rejected.
- An image or video whose number of pixels exceeds the configured maximum is rejected without being fully decoded.
- An audio or video file that lasts longer than the configured maximum is rejected.

### Fragmented upload

- A file sent in fragments is validated as a whole: it is accepted only after all its fragments have arrived and the complete file has passed every validation.
- A fragment larger than the configured fragment size is rejected.
- With the default value, an interrupted upload leaves nothing on the server and starts over.
- When the use case allows resuming, an interrupted upload continues where it stopped until the configured time runs out; after that, its parts are discarded.
- Nobody but the sender who started an upload can continue it or read its parts.

### File name

- An accepted file is stored under a generated name that does not depend on the original name; the original name is only kept as data.
- Two uploads with the same original name produce two different files; neither overwrites the other.
- No original name, however malicious (with relative or absolute paths), causes a file to be stored outside its destination.
- A file whose original name contains control characters or invisible format characters (null byte, text direction override, zero width) is rejected.
- The original name is kept normalized: two names that look the same but use different Unicode characters are recorded the same.

### Content

- The library never modifies a file: the stored bytes are exactly the bytes received. A file with active content is rejected, not repaired.
- A PDF with JavaScript, automatic actions or actions that launch programs, or content obfuscated to hide them, is rejected.
- A PDF with a link to a web or email address is rejected, unless its use case's parameterization accepts links; an address written as plain text is not a link.
- Even when its use case accepts links, a PDF with a link to another file or to a network location is rejected.
- An Office Open XML or OpenDocument file with macros, embedded objects from other applications, or external resources or data connections that load by themselves is rejected.
- A CSV or TSV file with a cell that a spreadsheet would run as a formula is rejected; a plain number such as `-5` is not a formula.
- A file whose XML tries to load external entities (references to files or addresses outside the file), or whose entities expand disproportionately, is rejected without resolving them.
- A file with a link whose address runs code, such as `javascript:`, is rejected, even if the reader must click it.
- Outside PDF, a file with hyperlinks that the reader must click, and no active content, is accepted.
- A file whose analysis exceeds the configured maximum time or memory is rejected, and the other uploads keep being served normally.

### Compressed content

- An Office Open XML file, an OpenDocument file or an archive that, when decompressed, exceeds the configured limits on number of entries, total size or compression ratio is rejected without being fully decompressed.
- An Office Open XML file, an OpenDocument file or an archive with entries whose paths lead outside the package, or with symbolic links, is rejected.
- An archive is accepted only if every file inside it is of a type that its use case accepts and passes the validations of that type.
- An archive nested deeper than the configured maximum depth is rejected.

### Quotas

- When an end user reaches the configured maximum of files or bytes for a period in a use case, their following uploads in that use case are rejected until the period ends.
- Quotas are counted per end user as the site identifies them; the library does not authenticate end users.

### Delivery, replacement and deletion

- A file is delivered only after checking that its cryptographic hash still matches its stored bytes; if it does not, it is not delivered and the event is logged.
- A delivered file is sent with its real type and as a download, so the browser never runs it as part of the site (for example, an XML file cannot run code in the site's context).
- A replacement file is validated with the parameterization of its use case, like any upload; the previous file stays available until the new one is accepted, and if the new one is rejected, the previous one remains.
- A deleted file can no longer be delivered or replaced.

### Reject by default

- If a validation cannot be completed (because of an unexpected error or a file that cannot be analyzed), the file is rejected.
- A file only becomes available at its destination after passing every validation; a rejected file, a fragment or an incomplete upload never becomes available.

### Result and log

- The reason for each rejection belongs to a standardized list and does not reveal internal details (for example, server paths or analysis error messages).
- Two accepted files never receive the same identifier.
- The cryptographic hash of an accepted file corresponds exactly to the bytes that were received and stored.
- Every upload, delivery, replacement and deletion is logged with its result, its reason, the use case and, when the site identifies them, the end user.

## Constraints

- It is delivered as a library that each site incorporates into its own code, not as a separate service that has to be deployed and operated. Source: decision of the project owner, December 2026.
- It is reused in each site's interface as a React component. Source: requirement imposed on the project, December 2026.
- Its server part runs on each site's Node.js server. Source: decision of the project owner, December 2026.

## Out of scope

- Scanning files with antivirus or quarantining them with states (they require an antivirus service, contrary to installing no additional infrastructure; meanwhile, no file becomes available until it passes every validation).
- Modifying files: removing metadata (including the location in photos and videos), neutralizing formulas, re-encoding, or rebuilding documents without active content (the library rejects, it does not repair; a site that needs to remove location metadata does it itself).
- Accepting any extension outside the supported types, such as `.docm`, `.xlsm`, `.pptm`, `.pages`, `.html`, `.js` or `.exe`.
- Accepting these extensions, which were evaluated and discarded:
  - `.md` and `.svg`: they become HTML or run in a browser, with scripts, `javascript:` links and remote resources; accepting them safely would leave only plain text (Markdown) or reject almost every real file (SVG).
  - `.sql`, `.yaml` and `.yml`: code or configuration that a program runs or turns into objects; the library can only guarantee that they are text, and end users of a corporate site do not need them.
  - `.doc`, `.xls`, `.ppt` and `.rtf`: the usual vehicle for macros, DDE fields and embedded objects, in binary or lenient formats that cost more to inspect completely than they are worth; current office suites save DOCX, XLSX, PPTX or PDF.
  - `.tif`, `.tiff`, `.bmp` and `.avif`: TIFF lets data hide anywhere in the file and almost no browser shows it, BMP has no current use, and AVIF is still rare and complex; JPG and PNG replace them.
  - `.aac` and `.flac`: AAC is a stream of frames without a container (M4A carries the same audio in a container that can be validated), and FLAC is lossless music with no corporate use that allows arbitrary data blocks.
  - `.mkv` and `.avi`: almost nothing in a corporate context produces them; MKV allows files of any type attached inside the video, and AVI supports dozens of old codecs.
  - `.rar`, `.7z`, `.tar`, `.gz` and `.tar.gz`: reading RAR and 7z requires their makers' code, and their solid compression and encrypted names prevent inspecting them within limits; TAR and GZIP bring links, devices and content that is only known after decompressing it. The end user can send a ZIP.
- Guaranteeing that a file that passes every validation cannot exploit an unknown flaw in the program that opens it (only rebuilding the file or an antivirus reduce that risk further, and both are out of scope).
- Enabling or disabling security validations (they all always apply; the parameterization only adjusts their values within their ceilings).
- Defining rules or reviewing logs from a central place for all projects (best practices already come built in; each site configures its own parameterization and reviews its own log).
- Interfaces not built with React, and servers that do not run on Node.js.
- Showing the content of files to the end user, such as previews (the component only shows names, as plain text; a site that shows the original name elsewhere must treat it as untrusted text).
- Processing or transforming file content: optical character recognition (OCR), data extraction, format conversion, thumbnails or compression (each site that uses the library is responsible for it).
- Working as a document management system: search, file versioning, approval flows or business metadata.
- Authenticating or authorizing end users (the site does it: it decides who can upload, download, replace or delete, and tells the library who the end user is).
- Replacing the security reviews of the rest of the site (the library only covers uploading files and their delivery, replacement and deletion).

## Open questions

- What are the default value and the ceiling of each parameter (sizes per type, times, fragment size, how long interrupted uploads are kept, decompression, dimensions and duration, analysis and quotas)?
- When a security validation is fixed or added, how and how quickly must sites that already use the library receive the change?
- What is the list of standardized rejection reasons, and what additional detail of each rejection stays only in the log?
- Are rejected files kept for later analysis, or discarded? How long is the log kept?
- Are PDFs with embedded file attachments or with forms rejected, or are their attachments inspected like the files inside an archive?
- Should the links parameter also apply to Office Open XML and OpenDocument files, which can contain links too?
- Which text encodings are accepted in plain text and structured data files: only UTF-8, or also others that are common in spreadsheet exports?
- How are quotas applied in a use case where end users upload without identifying themselves, such as a public form?
- Does a replaced file keep its identifier or receive a new one?
- Does the component also let the end user download, replace or delete their files, or does each site do it with its own screens?
- Which languages do the component's texts come in, and what accessibility level must it meet?
- To be defined: maximum number of days for a developer to integrate file uploads for a new use case.
