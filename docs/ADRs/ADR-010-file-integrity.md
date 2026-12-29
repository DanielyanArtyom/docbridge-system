# ADR-010: File integrity: checksum from browser to destination

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §2 Key Terminologies, §3 Security, §4 JS-2, JS-8, §6 US-4, US-5, ADR-008, ADR-009, ADR-012, ADR-015, ADR-021 |

## Context

File integrity must be verified from upload to delivery (§3 Security). A checksum is recorded on upload and verified on delivery, and a mismatch fails the task (JS-8). The result of the integrity check is visible on each delivered file, so a user can show an auditor that the delivered document is the one they submitted (JS-8, US-5).

The browser calculates a checksum for each file before submission (Blueprint §2, Checksum). Files are up to 1 GB, and the UI must stay responsive while they are processed (JS-2). Files are uploaded straight to Blob Storage with a SAS that stays valid until shortly after the upload deadline (ADR-008), so a client could in principle overwrite a file after it has been verified. Imp. AF verifies files after upload, and Delivery AF delivers them (ADR-009).

## Decision required

Which checksum do we use, where is it calculated, and at which points is it verified?

## Alternatives evaluated

### 1. SHA-256 calculated in the browser, verified after upload and during delivery

The browser hashes each file before submission; Imp. AF and Delivery AF recalculate the hash from the stored file and compare.

| Pros | Cons |
|---|---|
| The reference hash comes from the user's own machine, so the evidence covers the whole path: browser, staging, destination | Hashing 1 GB in the browser takes noticeable time and needs an incremental hashing library, because the browser's built-in `crypto.subtle.digest` cannot hash a file in parts |
| SHA-256 is collision-resistant, so it holds up as audit evidence | The file is read in full by Imp. AF and again for every delivery |
| Independent of the storage provider's own checks | |

### 2. MD5 through Blob Storage's Content-MD5

The client sends an MD5 with the upload, and Blob Storage stores it as the blob's Content-MD5.

| Pros | Cons |
|---|---|
| Built into Blob Storage and its SDKs | For files uploaded in blocks, the whole-file MD5 is stored as given and not checked by the service, so it proves nothing on its own |
| | MD5 is broken for collisions, which makes it weak audit evidence |

### 3. Hash calculated on the server after upload

Imp. AF calculates the hash of the stored blob and records it; no hash comes from the browser.

| Pros | Cons |
|---|---|
| Nothing to compute in the browser | Proves only that the file did not change after it reached staging, not that staging holds the file the user selected |
| | Does not meet Blueprint §2, which puts the checksum in the browser before submission |

## Decision

**Option 1: SHA-256 calculated in the browser before submission, verified by Imp. AF after upload and by Delivery AF during delivery.**

Only a hash calculated on the user's machine before upload proves that the delivered document is the one the user submitted, which is what JS-8 asks for. MD5 (option 2) is weak evidence and is not verified for block uploads; a server-side hash (option 3) leaves the upload itself unproven.

Specifics of the decision:

- **In the browser.** The client hashes each file with an incremental SHA-256 library in a Web Worker, so the UI stays responsive (JS-2). The hash is part of the submission (ADR-008).
- **After upload.** Imp. AF reads the blob as a stream, calculates its SHA-256, and compares it with the submitted hash, together with the size and the type by content (ADR-008). It records the result and the blob's ETag. A mismatch fails the file's tasks with the reason "file failed verification: checksum mismatch" (ADR-009).
- **No change after verification.** Delivery AF reads the blob only with the ETag recorded at verification (`If-Match`). If the blob was overwritten after verification, the read fails and the task fails with the reason "file changed after verification". A repeated upload event for a verified file is ignored if the ETag is the same, because a queue can deliver an event twice. If the ETag differs, the file was overwritten: its tasks that are not finished fail with the same reason, and the file no longer counts as verified, so it cannot be downloaded (ADR-015) or sent to more destinations (ADR-012).
- **During delivery.** Delivery AF calculates the SHA-256 while it streams the file to the DMS and sends the submitted hash with it. The DMS Service calculates the hash of the bytes it received and creates the document only if the two match (ADR-021). Otherwise it rejects the file, and Delivery AF fails the task; there is nothing to remove.
- **Recorded per task.** Each task stores the submitted hash, the hash calculated at delivery and the result of the comparison. This is the integrity result shown on each delivered file (JS-8, US-5). It is kept after the file leaves staging.

We knowingly accept the time it takes to hash large files in the browser and the cost of reading each file again on every delivery.

## Ratified by

