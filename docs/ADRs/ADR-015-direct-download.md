# ADR-015: File download directly from storage

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §2 Assumptions, §3 Security, §4 JS-7, §6 US-6, ADR-001, ADR-004, ADR-005, ADR-008, ADR-010, ADR-011, ADR-012, ADR-016, ADR-022 |

## Context

A team member can download a file a teammate submitted, for example when the teammate is not available (JS-7, US-6). Rules:

- **Access.** Any member of a team the file was sent to can download it. For everyone else the file looks as if it does not exist (US-6).
- **Path.** The download goes directly from storage, not through our servers (US-6).
- **Availability.** Files remain available for 30 days after the job completes; then they are deleted (ADR-011). Documents cannot be downloaded from the DMS in Release 1 (Blueprint §2).

Files are up to 1 GB and stay in staging in Blob Storage, which has a public endpoint (ADR-008, ADR-022). Users are DocBridge users with JWTs from Auth Service, not Azure identities, so they cannot access Blob Storage on their own. The HTTP services run on Container Apps behind the Gateway (ADR-004, ADR-005), which are built for short JSON requests. The DMS owns team membership, and DocBridge asks it through its API (ADR-001).

## Decision required

How does an authorized user get a staged file without the bytes passing through our servers, and who counts as authorized?

## Alternatives evaluated

### 1. Short-lived read SAS issued by DocBridge API

The client asks DocBridge API for a download. The API checks access and returns a pre-signed URL valid for one blob for a few minutes; the browser downloads straight from Blob Storage.

| Pros | Cons |
|---|---|
| Bytes go straight from Blob Storage to the browser, as US-6 requires | Whoever holds the URL can use it until it expires, so it must be short-lived |
| The access check stays in DocBridge API, where the access rule lives | A download cannot be stopped once it has started |
| Same mechanism and the same user delegation key as uploads (ADR-008) | |

### 2. Stream the file through DocBridge API

The API checks access, reads the blob and streams it to the browser.

| Pros | Cons |
|---|---|
| Full control: the API sees every download and can stop it | Contradicts US-6: bytes pass through our servers |
| | Up to 1 GB per download through the Gateway and Container Apps, which limits a request to 240 seconds |

### 3. CDN with signed URLs

The file is served through a CDN in front of Blob Storage, with a token issued by DocBridge API.

| Pros | Cons |
|---|---|
| Fast downloads from edge locations | Caching confidential clinical documents at edge locations adds places where a copy lives |
| | Another component and token scheme for a download pattern that does not benefit from caching: each file is fetched rarely |

## Decision

**Option 1: a short-lived read SAS issued by DocBridge API after an access check.**

It is the only option that keeps bytes off our servers while the access check stays in our API. Streaming through the API (option 2) breaks US-6, and a CDN (option 3) adds edge copies of confidential documents with no caching benefit.

Specifics of the decision:

- **Who may download.** A user may download a file if they are a member of at least one team the file was sent to, even if it was also sent to other teams. This applies to the submitter too. A cancelled destination does not count (ADR-012). DocBridge API asks the DMS for the user's teams, as it does for the job list (ADR-016). The rule is per file, not per job: whoever may see a job sees all of it, but can download only the files of their own teams.
- **Only verified files.** Before Imp. AF has verified a file, nobody knows whether it is the one that was declared. If a verified file was overwritten later (ADR-010), it no longer counts as verified and cannot be downloaded.
- **404 for everything else.** A user without access, a file that does not exist, a file that is not verified and a file already deleted from staging all get the same 404.
- **Narrow SAS.** A user delegation SAS (ADR-008) with read permission on one blob, HTTPS only, valid for 120 seconds. It makes the browser save the file under its original name instead of opening it.
- **Log.** Every issued download URL is written to the application log with the IDs of the user, the file and the job, and the time. The URL itself is never logged. There is no separate table for it in Release 1.
- **After retention.** When Timer AF deletes staged files 30 days after the job completes (ADR-011), downloads return 404. The delivered copies remain in the DMS.

We knowingly accept that a download URL works for anyone who holds it during its 120 seconds, and that a started download cannot be stopped.

## Ratified by

