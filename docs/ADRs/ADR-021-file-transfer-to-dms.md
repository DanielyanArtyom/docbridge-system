# ADR-021: How a file gets from staging into the DMS

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §4 JS-8, §5 High level design, §6 US-4, §8 Risks, ADR-001, ADR-004, ADR-007, ADR-010, ADR-014, ADR-016, ADR-022 |

## Context

A verified file waits in staging, which belongs to DocBridge. Delivery AF has to bring it into the DMS, once per destination (ADR-007). The DMS Service owns the documents and is the only one with access to their storage (ADR-001, ADR-022).

When it receives a file, the DMS Service has three duties: check that the submitter may still use the destination, make sure the received bytes match the submitted SHA-256 (ADR-010), and record the document in its own database.

Files are up to 1 GB, and one batch can hold up to 100 files for 20 destinations, which is up to 2 TB of transfers. The DMS Service runs on Container Apps, where a request is limited to 240 seconds (ADR-004). A 1 GB file fits into this only at 4.2 MB/s or faster.

The same delivery can be attempted more than once, after an error or a crash (ADR-014).

## Decision required

How do the bytes of a file travel from staging into the storage of the DMS?

## Alternatives evaluated

### 1. Delivery AF sends the file to the DMS API

Delivery AF reads the file from staging and streams it to the DMS Service in one request. The DMS Service checks and stores it while it receives it.

| Pros | Cons |
|---|---|
| One request, one answer: when it ends, the document exists or the reason for the failure is known | A 1 GB file must fit into 240 seconds |
| The DMS Service sees every byte, so it calculates the SHA-256 itself | A broken connection means sending the file from the beginning |
| The DMS knows nothing about staging, and calls go only from DocBridge to the DMS (ADR-001) | The bytes pass through both the worker and the DMS Service |

### 2. The DMS fetches the file through a link

Delivery AF sends the description of the file and a short-lived SAS link. The DMS Service answers at once and downloads the file from staging in the background.

| Pros | Cons |
|---|---|
| The transfer is not bound to one request, so the 240 seconds do not matter | The DMS needs a background process and a transfer status of its own |
| The DMS Service still calculates the SHA-256 itself | DocBridge has to ask for the result again and again, or the DMS has to call DocBridge, which ADR-001 does not allow in Release 1 |
| The bytes pass only through the DMS Service | The DMS depends on the staging of DocBridge |

### 3. Azure Storage copies the file

The DMS Service tells Azure Storage to copy the file from staging into its own storage account.

| Pros | Cons |
|---|---|
| No bytes pass through our code | Azure Storage does not calculate SHA-256, only MD5 and CRC64, so the DMS has to read the whole copy again to verify it |
| | A file that fails the check is already stored and has to be removed |

### 4. Delivery AF writes into the storage of the DMS

The DMS Service issues a short-lived write link, Delivery AF writes the file and then confirms it.

| Pros | Cons |
|---|---|
| No bytes pass through the DMS Service | DocBridge writes into storage that belongs to the DMS, against ADR-001 |
| No limit of 240 seconds on the transfer | Three steps instead of one, and unconfirmed files have to be cleaned up |
| | The DMS has to read the file again to verify the SHA-256 |

## Decision

**Option 1: Delivery AF sends the file to the DMS API in one request.**

It is the simplest way that leaves the DMS Service in full control of its documents: it checks access, calculates the SHA-256 and writes to its own database and storage. Options 3 and 4 need a second full read to verify the file. Option 2 removes the time limit, but it adds a background process and a second status to keep in step, so we keep it as the fallback.

Specifics of the decision:

- **Description first.** The request starts with the task ID, the destination, the submitter, the file name and the submitted SHA-256. The DMS Service checks the access of the submitter before it reads any bytes of the file.
- **Streaming.** Neither side holds the file in memory or on disk. The DMS Service writes the bytes to its storage in blocks while it calculates the hash. The request size limit of the web server, about 28.6 MB by default, is raised for this operation only.
- **Nothing half-stored.** The blocks become a document only after the hash matches. If it does not match or the connection breaks, no document appears, and Azure Storage discards the unused blocks by itself.
- **One document per task.** The DMS keeps the task ID with the document, and it is unique. If the same task arrives again, the DMS returns the existing document and stores nothing new.
- **Answers.** Access refused, destination not found and hash mismatch are permanent failures. Server errors, overload and timeouts are transient and are retried (ADR-014).
- **Identity.** Delivery AF calls with a service token and names the submitter (ADR-016).

We knowingly accept that every delivery moves the file through two of our components, that an interrupted transfer starts again from the beginning, and that 1 GB files depend on the speed of the network inside Azure.

## Rollout note

Test the delivery of a 1 GB file first, before the rest of the pipeline is built (Blueprint §8). The Microsoft documentation does not say clearly whether 240 seconds limits the whole request or only the time without data. If a 1 GB file does not fit reliably, move to option 2 and record it in a new ADR.

## Ratified by
