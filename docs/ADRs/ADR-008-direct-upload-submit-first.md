# ADR-008: How files reach staging: direct upload after submission

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §4 JS-2, JS-3, §5 High level design, §6 US-4, ADR-002, ADR-005, ADR-007, ADR-010, ADR-011, ADR-022 |

## Context

A submission carries up to 100 files of up to 1 GB each (PDF, DOCX, XLSX, PNG, JPG), so one batch can be up to 100 GB. Files wait in staging (Azure Blob Storage, encrypted at rest) until they are delivered (Blueprint §5).

The requirements that shape the upload:

- **Fast acknowledgement.** The API confirms a submission in under 500 ms at p99, regardless of batch size (JS-3).
- **Responsive UI with progress.** The UI stays responsive while files are selected and uploaded, and shows the progress of each file (JS-2, US-4).
- **Validation before acceptance.** The API checks access, file type and size before it accepts a job (US-4).
- **Integrity.** The browser calculates a checksum for each file before submission; the file is verified on upload and on delivery (ADR-010, JS-8).
- **No secrets in source code**, and everything runs locally with `docker compose` (§3).

The HTTP services run on Container Apps (ADR-004) behind the Gateway (ADR-005). Both are built for short JSON requests, not for streaming gigabytes. Submissions become jobs and tasks through queues (ADR-007).

## Decision required

How do the files get from the browser into staging, and does the upload happen before or after the submission?

## Alternatives evaluated

### 1. Submit first, then upload directly to Blob Storage with pre-signed URLs

The client submits the job metadata (files, checksums, mapping). The API validates it, stores the job, and returns one pre-signed upload URL (SAS) per file. The browser then uploads each file straight to Blob Storage.

| Pros | Cons |
|---|---|
| File bytes never pass through the Gateway or the API: no load, timeouts or size limits on our HTTP services | A SAS cannot limit the size or the content of what is uploaded, so type, size and checksum must be verified again after upload |
| The submission is small, so it is acknowledged in under 500 ms for any batch | Tasks exist before their files, so a task needs an "awaiting upload" state and a deadline for files that never arrive (ADR-009, ADR-011) |
| Delivery of a file starts as soon as that file is verified, while other files are still uploading | The browser tab must stay open until the uploads finish |
| The job and its tasks are visible to the user and teammates right after submission | Blob Storage must allow cross-origin uploads from the SPA's origin |
| Blob Storage scales uploads for us; the browser uploads in blocks, in parallel, and retries a failed block without restarting the file | |

### 2. Upload first, directly to Blob Storage, then submit

The client asks for a pre-signed URL per file, uploads all files, and submits the job only when every file is in staging.

| Pros | Cons |
|---|---|
| File bytes bypass our HTTP services, as in option 1 | The user waits for the whole batch to upload, up to 100 GB, before the job exists; nothing is tracked or delivered in the meantime |
| A job is created only when all its files are present: no "awaiting upload" state and no upload deadline | Delivery starts only after the last file is uploaded |
| | Files of a batch that is never submitted stay in staging as orphans and need their own clean-up |
| | Access and type checks happen at submission, after up to 100 GB has already been uploaded |

### 3. Upload through DocBridge API

The client sends each file to DocBridge API, which streams it into Blob Storage.

| Pros | Cons |
|---|---|
| The API sees every byte, so it can check type, size and checksum while it writes the file | Up to 100 GB per batch passes through the Gateway and Container Apps, which are built for short requests; Container Apps limits a request to 240 seconds |
| The client needs no access to storage | API instances are busy streaming files, so uploads compete with user requests and the API must scale for bandwidth, not for users |
| | Contradicts the pattern already set for downloads, which go directly from storage (US-6) |

## Decision

**Option 1: submit first, then upload directly to Blob Storage with pre-signed URLs returned in the submission response.**

Direct upload keeps gigabytes away from the Gateway and the API, which are sized for 200 concurrent users making small requests (option 3 rejected). Submitting first lets the API acknowledge any batch in under 500 ms, makes the job visible at once, and lets delivery of each file start as soon as that file is verified instead of after the whole batch (option 2 rejected). The price is that a task can exist before its file, which ADR-009 and ADR-011 handle with the "awaiting upload" state and the upload deadline.

Specifics of the decision:

- **User delegation SAS.** The API signs SAS URLs with a user delegation key obtained through its Managed Identity, never with the storage account key. No storage key exists in the configuration (ADR-002).
- **Narrow SAS.** Each URL grants create and write on exactly one blob, over HTTPS only, and expires a short time after the upload deadline. The blob name is generated by the server from the job and file IDs; the client's file name is kept as metadata only.
- **New URL on request.** For a job they submitted, the user can get a fresh SAS for a file that is still awaiting upload. This covers an expired URL and lets the user resume after closing the tab, as long as the upload deadline has not passed.
- **Verification after upload.** Because a SAS cannot limit size or content, Imp. AF checks the uploaded file's size, its type by content (not by extension) and its checksum against what was declared at submission. A mismatch fails the file's tasks with a reason (ADR-010).
- **Upload event.** When a blob is committed, Blob Storage raises a BlobCreated event through Event Grid into the Upload event queue, which triggers Imp. AF (Blueprint §5). Events that Event Grid could not deliver are kept in a separate container, and Timer AF finds the files whose event was lost (ADR-011).
- **Public endpoint.** The browser can reach staging only through its public endpoint, so staging stays outside the private network and is protected by the SAS alone (ADR-022).
- **Local development.** Azurite accepts the same kind of SAS but raises no upload events. In `docker compose` a small development-only component puts the event into the Upload event queue instead of Event Grid.
- **Cross-origin uploads.** Blob Storage allows cross-origin `PUT` requests from the SPA's origin only.

We knowingly accept that the browser must stay open while files upload, that files are validated only after they reach staging, that tasks need a waiting state and a deadline, and that the local setup imitates the upload event.

## Ratified by

