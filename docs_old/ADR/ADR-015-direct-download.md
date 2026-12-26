# ADR-015: File download directly from storage

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 07.12.2026 |
| Related | Blueprint PAS-001 §3 Security, §4 JS-6, JS-7, §6 US-4, ADR-002, ADR-004, ADR-005, ADR-008, ADR-011 |

## Context

A team member can download a file a teammate submitted, for example when the teammate is not available (JS-7, US-4). Rules:

- **Access.** Users outside the team receive 404, so the file's existence is not revealed (JS-7, §3 Security).
- **Path.** The download goes directly from storage, not through the application servers (JS-7).
- **Availability.** Files remain available for 30 days after the job completes; then they are deleted (ADR-011).

Files are up to 1 GB and stay in staging in Blob Storage (ADR-008). Users are DocBridge users with JWTs from Auth Service, not Azure identities, so they cannot access Blob Storage on their own. The HTTP services run on Container Apps behind API Management (ADR-004, ADR-005), which are built for short JSON requests. Access to destinations is decided by the DMS: DocBridge reads it through the DMS API.

## Decision required

How does an authorized user get a staged file without the bytes passing through our application servers, and who counts as authorized?

## Alternatives evaluated

### 1. Short-lived read SAS issued by DocBridge API

The client asks DocBridge API for a download. The API checks access and returns a pre-signed URL valid for one blob for a few minutes; the browser downloads straight from Blob Storage.

| Pros | Cons |
|---|---|
| Bytes go straight from Blob Storage to the browser, as JS-7 requires | Whoever holds the URL can use it until it expires, so it must be short-lived |
| The access check stays in DocBridge API, where the access rule lives | A download cannot be stopped once it has started |
| Same mechanism and the same user delegation key as uploads (ADR-008) | |

### 2. Stream the file through DocBridge API

The API checks access, reads the blob and streams it to the browser.

| Pros | Cons |
|---|---|
| Full control: the API sees every download and can stop it | Contradicts JS-7: bytes pass through the application servers |
| | Up to 1 GB per download through API Management and Container Apps, which are built for short requests |

### 3. CDN with signed URLs

The file is served through a CDN in front of Blob Storage, with a token issued by DocBridge API.

| Pros | Cons |
|---|---|
| Fast downloads from edge locations | Caching confidential clinical documents at edge locations adds places where a copy lives |
| | Another component and token scheme for a download pattern that does not benefit from caching: each file is fetched rarely |

## Decision

**Option 1: a short-lived read SAS issued by DocBridge API after an access check.**

It is the only option that keeps bytes off our servers (JS-7) while the access check stays in our API. Streaming through the API (option 2) breaks JS-7, and a CDN (option 3) adds edge copies of confidential documents with no caching benefit.

Specifics of the decision:

- **Who may download.** A user may download a file if they are a member of at least one team the file was sent to, even if it was also sent to other teams. This applies to the submitter too. DocBridge reads the user's teams from the DMS API, as it does when it decides which jobs a user sees (JS-6). The rule is per file, not per job: a job can send different files to different teams, and a user on one team must not get another team's file.
- **404 for everything else.** A user without access, a file that does not exist, and a file already deleted from staging all get the same 404.
- **Narrow SAS.** A user delegation SAS (ADR-008) with read permission on one blob, HTTPS only, valid for 120 seconds. It sets `Content-Disposition` so the browser saves the file under its original name.
- **Audit trail.** Every issued download URL is logged with the user, the file, the job and the time.
- **After retention.** When Timer AF deletes staged files 30 days after the job completes (ADR-011), downloads return 404. The delivered copies remain in the DMS.

We knowingly accept that a download URL works for anyone who holds it during its 120 seconds, and that a started download cannot be stopped.

## Ratified by

