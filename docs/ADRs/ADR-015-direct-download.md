# ADR-015: Download of documents from the DMS

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 02.01.2027 |
| Related | Blueprint PAS-001 §2 Context, §3 Security, §4 JS-7, §6 US-6, ADR-001, ADR-004, ADR-005, ADR-006, ADR-008, ADR-011, ADR-016, ADR-021, ADR-022 |

## Context

A team member can download a document a teammate submitted, for example when the teammate is not available (JS-7, US-6). Rules:

- **Access.** Any member of the team a document belongs to can download it. For everyone else it looks as if it does not exist (US-6).
- **Path.** The bytes go directly from storage to the browser, not through our servers (US-6).

A delivered file exists in two places. The DMS keeps the document for good, together with its binder and its team, and decides who may access it (ADR-001). Staging, which belongs to DocBridge, keeps the uploaded file only until 30 days after the job completes (ADR-011). DocBridge exists to bring files into the DMS; storing documents and giving access to them has always been the job of the DMS.

Files are up to 1 GB. Users have JWTs from Auth Service, not Azure identities, so they cannot access Blob Storage on their own. The HTTP services run on Container Apps behind the Gateway (ADR-004, ADR-005), which are built for short JSON requests.

## Decision required

Which service gives a user a document, and how do the bytes reach the browser?

## Alternatives evaluated

### 1. The DMS Service issues a short-lived read SAS to the document

The client asks the DMS Service for a download. The DMS checks the membership in its own database and returns a pre-signed URL for one blob; the browser downloads straight from the document storage of the DMS.

| Pros | Cons |
|---|---|
| The owner of the documents and of the permissions answers alone: no call between services and no cached membership | The document storage needs a public endpoint, protected by the SAS and by identity, like staging (ADR-022) |
| A document can be downloaded at any time, not only for 30 days | Only a delivered document can be downloaded, not a file that is still on its way or whose delivery failed |
| Bytes go straight from Blob Storage to the browser | Whoever holds the URL can use it until it expires, so it must be short-lived |
| DocBridge does only one thing: it delivers files | |

### 2. DocBridge API issues a short-lived read SAS to the file in staging

DocBridge API asks the DMS which teams the user is in, compares them with the destinations of the file, and returns a pre-signed URL to the file in staging.

| Pros | Cons |
|---|---|
| The document storage of the DMS stays private | A second service gives access to documents, next to the DMS |
| A file can be downloaded before it is delivered, or after its delivery failed | A file can be downloaded only until 30 days after its job completes |
| | Access depends on a list of teams that DocBridge reads from the DMS and caches |

### 3. The DMS Service streams the document

The DMS Service checks access, reads the blob and streams it to the browser.

| Pros | Cons |
|---|---|
| The document storage stays private, and the DMS can stop a download | Contradicts US-6: bytes pass through our servers |
| | Up to 1 GB per download through the Gateway and Container Apps, which limits a request to 240 seconds |

### 4. CDN with signed URLs

The document is served through a CDN in front of Blob Storage, with a token issued by the DMS Service.

| Pros | Cons |
|---|---|
| Fast downloads from edge locations | Caching confidential clinical documents at edge locations adds places where a copy lives |
| | Another component and token scheme for a pattern that does not benefit from caching: each document is fetched rarely |

## Decision

**Option 1: a short-lived read SAS issued by the DMS Service.**

Documents and the right to see them belong to the DMS, so it is the DMS that gives them out. Option 2 makes DocBridge a second door to the same documents, and that door closes after 30 days. Streaming (option 3) does not fit files of up to 1 GB, and a CDN (option 4) adds copies of confidential documents with no benefit.

Specifics of the decision:

- **Who may download.** A member of the team the document belongs to. The DMS reads the membership from its own database on every request, without a cache. The same rule applies to the submitter. A file sent to several teams became a separate document in each of them, and each team downloads its own.
- **Where the client gets the document ID.** From the job: for a completed task DocBridge API returns the ID of the document, if its team is one of the teams of the user (US-5). The DMS checks the access itself, whatever the client sends.
- **Only verified documents.** A document exists in the DMS only after its SHA-256 matched (ADR-021), so there is nothing else to check.
- **DocBridge flag.** It is not checked: when DocBridge is turned off for a team, its documents stay available to the members (ADR-016).
- **404 for every refusal.** A document that does not exist and a document of another team get the same 404.
- **Narrow SAS.** A user delegation SAS, signed through the Managed Identity of the DMS Service, as for uploads (ADR-008): read permission on one blob, HTTPS only, valid for 120 seconds. It makes the browser save the document under its original name instead of opening it.
- **Log.** Every issued download URL is written to the application log with the IDs of the user, the document and the team, and the time. The URL itself is never logged. There is no separate table for it in Release 1.
- **Staging is not used for downloads.** It serves only uploads and deliveries.

We knowingly accept that the document storage has a public endpoint, that a file whose delivery failed cannot be downloaded, that a download URL works for anyone who holds it during its 120 seconds, and that a started download cannot be stopped.

## Ratified by
