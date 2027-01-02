# ADR-021: How a file gets from staging into the DMS

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §4 JS-8, §6 US-4, §8, ADR-001, ADR-004, ADR-010, ADR-014, ADR-016

## Context

Delivery AF brings a verified file of up to 1 GB into the DMS, once per destination. The DMS must check access and the SHA-256 and store the document. A request to it is limited to 240 seconds. How do the bytes travel?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Delivery AF sends the file to the DMS API** | One request, one answer; the DMS checks every byte itself | 1 GB must fit into 240 seconds; a broken transfer starts again |
| 2. The DMS fetches the file through a link | No 240-second limit | The DMS needs a background process and a transfer status |
| 3. Azure Storage copies the file | No bytes through our code | No SHA-256, so the DMS reads the whole copy again |
| 4. Delivery AF writes into the storage of the DMS | No 240-second limit | Breaks the ownership of ADR-001; a second full read |

## Decision

**Option 1.** It is the simplest way that leaves the DMS in control of its documents. Option 2 is the fallback. We accept that 1 GB files depend on the network speed inside Azure.

- **Description first:** task ID, destination, submitter, file name, SHA-256. Access is checked before any bytes are read.
- **Streaming.** Nobody holds the file in memory or on disk. The request size limit is raised for this operation only.
- **Nothing half-stored.** The blocks become a document only if the hash matches.
- **One document per task.** A repeated task returns the existing document.
- **Failures.** Access refused, destination not found and hash mismatch are permanent; server errors and timeouts are retried (ADR-014).
- **Identity.** A service token that names the submitter (ADR-016).

**Check first:** deliver a 1 GB file before the pipeline is built. If it does not fit reliably, move to option 2 with a new ADR.
