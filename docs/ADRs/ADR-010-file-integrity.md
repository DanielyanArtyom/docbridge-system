# ADR-010: File integrity: checksum from browser to destination

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §2, §3, §4 JS-8, ADR-008, ADR-009, ADR-021

## Context

A user must be able to prove to an auditor that the delivered document is the one they submitted (JS-8). Files are up to 1 GB, and an upload link still works after the file was verified. Which checksum do we use, and where is it checked?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. SHA-256 in the browser, checked after the upload and at delivery** | Covers the whole path from the user's machine; strong evidence | Hashing 1 GB takes time; the file is read again for every delivery |
| 2. MD5 of Blob Storage | Built in | Not checked for uploads in blocks; weak evidence |
| 3. SHA-256 on the server after the upload | Nothing to do in the browser | Does not prove that the upload itself was correct |

## Decision

**Option 1.** Only a hash made before the upload proves that the document is the submitted one. We accept the time for hashing and the repeated reads.

- **Browser.** Hashes in parts in a Web Worker, so the page stays responsive.
- **After the upload.** Imp. AF compares SHA-256, size and type by content, and stores the ETag of the blob. A mismatch fails the tasks of the file.
- **At delivery.** Delivery AF hashes the bytes it sends. The DMS hashes the bytes it receives and creates the document only if they match (ADR-021).
- **Overwritten file.** Delivery AF reads only the verified ETag. An upload event with the same ETag is ignored. With a new ETag the file is no longer verified and its unfinished tasks fail with "file changed after verification". Delivered documents stay valid.
- **Proof.** Each task keeps both hashes and the result, also after the file leaves staging.
