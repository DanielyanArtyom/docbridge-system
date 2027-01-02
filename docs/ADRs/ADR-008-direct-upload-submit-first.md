# ADR-008: How files reach staging: direct upload after submission

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §4, §6 US-4, ADR-007, ADR-009, ADR-010, ADR-011, ADR-022

## Context

A batch can be up to 100 GB, but must be confirmed in under 500 ms. Our HTTP services are built for short requests. How do files get into staging, before or after the submission?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Submit first, then upload directly with SAS links** | Files bypass our services; fast confirmation; a file is delivered as soon as it is verified | Tasks wait for their files; files are checked only after the upload |
| 2. Upload directly first, then submit | No waiting state | The user waits for the whole upload before the job exists; abandoned files stay in staging |
| 3. Upload through DocBridge API | Checks while receiving | Up to 100 GB through our services; 240 seconds per request |

## Decision

**Option 1.** It keeps large files away from our services and confirms any batch at once. We accept a waiting state with a deadline (ADR-009, ADR-011), and that the tab must stay open during the upload.

- **Link.** A user delegation SAS signed through Managed Identity: create and write on one blob, HTTPS only, valid until shortly after the upload deadline.
- **Blob name** comes from the job and file IDs. The user's file name is only metadata.
- **New link.** The submitter can get one for a file that is still awaiting upload, until the deadline. This is how an interrupted upload continues.
- **Check after the upload.** Imp. AF checks size, type by content and checksum (ADR-010).
- **Upload event.** Blob Storage → Event Grid → Upload event queue → Imp. AF. Undelivered events go to a separate container, and Timer AF finds files whose event was lost (ADR-011).
- **Access.** Staging has a public endpoint (ADR-022) and accepts cross-origin uploads only from the SPA.
- **Locally** Azurite raises no events, so a small development-only component sends them.
