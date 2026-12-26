# PAS-001 - DocBridge Blueprint

| Field | Value |
|---|---|
| Document Type | Blueprint |
| Status | Draft |
| Last Updated | 26.12.2026 |

### Change Log

| Version | Changes | Date | Author |
|---|---|---|---|
| 1 | Initial Draft | 02.12.2026 | Artyom |
| 2 | Updated Diagrams and  Added User Stories | 05.12.2026 | Artyom |
| 3 | Updated ADR's and Blueprint schema| 09.12.2026 | Artyom |
| 4 | Added Releases (§8) with totals from the TDD | 09.12.2026 | Artyom |
| 5 | Service boundaries: users live in Auth Service and are created by an administrator with their teams, access by team membership, destinations read from the DMS Service through the Gateway, download rule per file | 26.12.2026 | Artyom |

---

## 1. Problem Statement

Clinical trial coordinators routinely need to upload the same set of documents to many destinations at once — for example, 10 regulatory documents that must land in 15 different team binders across 5 hospitals.

### Current State

| Pain Point | Description |
|---|---|
| Manual | Files are uploaded one at a time, one destination at a time |
| Repetitive | The same document is uploaded again for every team, binder, and folder |
| Slow | A single batch turns into dozens of separate upload actions |
| Error-prone | Files can be uploaded to the wrong destination or skipped entirely |
| Hard to monitor | Users have no single view of upload progress across destinations |
| Hard to recover | It is unclear which uploads succeeded and which failed |

### Impact

| Area | What happens |
|---|---|
| Time | 10 documents × 15 binders = 150 manual uploads for a single batch; coordinators spend hours on repetitive work |
| Lost files | A skipped upload goes unnoticed, and the document never reaches the site |
| Misplaced files | A document lands in the wrong binder, where the wrong team may see it |
| No confidence | Coordinators cannot confirm that every file reached its destination without checking each binder by hand |
| Compliance | Missing or misplaced regulatory documents put the trial at risk during audits |

As the number of documents, hospitals, and destinations grows, manual work increases linearly and creates reliability, compliance, and operational risks.

### What the client needs

A tool that lets a user:

1. Select multiple files in a single session
2. Map each file to one or more destinations (teams, binders, folders)
3. Submit the whole batch in one action
4. Track the progress of every individual upload
5. Know exactly which uploads succeeded and which failed

DocBridge is a standalone web application that delivers files into the document platform through its API.

## 2. Context

The client builds software for managing clinical trial documentation. Their core product is an electronic document management system: a highly structured, permission-controlled file store used by research teams across hospitals and biotech companies.

Documents are organized into a hierarchy:

- **Team**
  - **Binder** — a document collection
    - **Folder** — optional, can be nested
      - **Document**

A user only sees and acts on the parts of this hierarchy they are authorized to access.

### Key Terminologies

| Term | Definition |
|---|---|
| Team | A group of users who work together in the system |
| Binder | A managed collection of documents, containing folders and their files |
| Folder | Separate section which contains teams files |
| Document | A file that lives in the DMS hierarchy; before delivery it is called a "file" |
| Destination | A place where a file is delivered: a team's binder or a nested folder inside it |
| Submission (batch) | A set of files with assigned destinations, sent by the user in a single action; each submission creates one job |
| Job | A collection of tasks created from a single submission |
| Task | A single file-to-destination pair |
| Delivery | Delivery of one file to one destination; a synonym for task |
| Task lifecycle | **awaiting upload** (task created, its file has not yet arrived and been verified) → **pending** (file verified, task queued, no worker has picked it up yet) → **in-progress** (a worker has taken the task) → **completed** / **failed**; a task can also fail while awaiting upload |
| Aggregate job status | The status of the whole job, derived from the statuses of its tasks |
| Checksum | A file's hash, recorded on upload and verified on delivery to confirm the file arrived intact |
| Staging | Temporary encrypted storage of files in blob storage between submission and delivery; files are removed according to the retention policy |

### Related Documentation

[Design Requirements](https://docs.google.com/document/d/1-p6qBirF_B1tbUnb284egHBKmg-vrHdi6eDn6U-cKps/edit?tab=t.0)

### Assumptions

- No integrated systems, whole components will be created in our own way
- Possible staging a file, to be able add or remove destinations later on
- There is no user without any team. An administrator creates the user and assigns the teams at the same time; there is no public sign-up
- Access is decided by team membership only: a member of a team can read and upload in all its binders. There are no roles and no permissions per binder in Release 1
- Each worker works independtly, without blocking or affecting to others
- User can download only his teams files: a file belongs to a team if it was sent to that team, even if it was also sent to others

## 3. Definition of Done

A user submits a batch of files to their destinations in one action, and the system accepts it instantly without blocking them. Each file then reaches its destination asynchronously and independently of the others, and no file is ever lost silently: every delivery either completes or fails with a visible reason.

DocBridge is done when:

**Functionality**
- All user stories US-1 to US-5 are implemented and their expected outcomes are met
- A batch of 100 files to 20 destinations (2,000 deliveries) can be submitted, processed, and tracked end to end

**Reliability**
- Delivery failure rate stays at or below 0.1% under normal operating conditions
- Transient failures are retried at least 3 times before a delivery is marked as failed
- Every failed delivery is recorded with a reason; no delivery ends without a final status
- The system sustains 90,000 deliveries per day and 200 concurrent users
- Availability target of 99.9% is met

**Security**
- Every API endpoint rejects unauthenticated requests
- Users can access only the jobs and files of their teams
- Files are encrypted at rest using a cloud key management service
- File integrity is verified from upload to delivery
- No secrets are stored in source code
- Staged files are deleted 30 days after job completion

**Operability**
- Deployment to the cloud is fully automated, with no manual steps beyond initial credentials setup
- All configuration comes from environment variables or a secrets manager
- All services run locally with `docker compose` against emulated or dev cloud resources

## 4. Job Stories

### JS-1: See only accessible destinations

**When** I choose where to send documents, **I want to** see only the binders I have access to, **so I can** be sure no document lands in another team's binder.

**Acceptance criteria:**
- The destination browser lists only the teams the user is a member of, with their binders and nested folders (FR1, FR7)
- It loads in < 1 s for a user with access to up to 50 teams (NFR Performance)
- A submission targeting a destination outside the user's teams is rejected, even if sent directly to the API (FR7, NFR Security)

### JS-2: Map files to destinations in one session

**When** a set of documents must go to several destinations, **I want to** assign each file to one or more destinations in one session, **so I can** avoid repeating the same upload.

**Acceptance criteria:**
- One file can be assigned to many destinations, and one destination can receive many files (FR2)
- Up to 100 files and 20 destinations per submission, up to 2,000 file–destination pairs (NFR Scale)
- Only PDF, DOCX, XLSX, PNG and JPG files up to 1 GB are accepted (NFR Scale)
- The UI stays responsive while files are being selected and uploaded (NFR Performance)

### JS-3: Submit without blocking main UI

**When** I submit a large batch, **I want** the system to accept it right away, **so I can** get back to my work while the files are delivered.

**Acceptance criteria:**
- Submission is acknowledged in < 500 ms at p99, regardless of batch size (FR3, NFR Performance)
- The user sees a confirmation that the job was accepted (FR3)
- The new job appears in the user's list of active jobs (FR3)

### JS-4: Track every delivery

**When** I have submitted a batch, **I want to** see the status of each file in each destination, **so I can** confirm the documents arrived without checking each binder.

**Acceptance criteria:**
- Every file–destination pair has its own status: pending, in-progress, completed or failed (FR4, FR5)
- The job shows an aggregate status derived from its tasks (FR5)
- Statuses update automatically, without reloading the page (FR5)
- One failed delivery never blocks or cancels the others in the same job (FR4, NFR Reliability)

### JS-5: Understand why a delivery failed

**When** a delivery fails, **I want to** see the reason, **so I can** fix the problem instead of guessing.

**Acceptance criteria:**
- Transient failures are retried automatically, at least 3 times, before the task is marked as failed (NFR Reliability)
- A failed task shows the reason with enough detail to understand what went wrong (FR6, NFR Reliability)
- No failure is silent: every failed delivery is recorded and visible on its job (NFR Reliability)

### JS-6: Check an old job

**When** a teammate asks whether a past job was delivered, **I want to** open it and see the status of each file, **so I can** answer with confidence.

**Acceptance criteria:**
- Users can see both active and past jobs (FR3)
- A user sees the jobs they submitted and every job with at least one destination in their teams, including jobs submitted by teammates, since binder content is shared within the team (FR3, FR7, FR8)
- A past job shows the final status of every delivery and the reason for each failure (FR5, FR6)

### JS-7: Get a file my teammate submitted

**When** I need a teammate's file and they are not available, **I want to** download it myself, **so I can** keep working.

**Acceptance criteria:**
- A user can download a file if they are a member of at least one team the file was sent to, even if it was also sent to other teams (FR7, FR8)
- Users who are in none of the file's teams receive 404, so the file's existence is not revealed (FR7, NFR Security)
- The download goes directly from storage, not through the application servers (FR8)
- Files remain available for 30 days after the job completes, then are deleted by lifecycle policy (NFR Security)

### JS-8: Prove a document arrived intact

**When** an auditor asks for proof that a delivered document is the one I submitted, **I want to** show a record that the files match, **so I can** give evidence instead of my word.

**Acceptance criteria:**
- A checksum is recorded on upload and verified on delivery; a mismatch fails the task (FR6, NFR Security)
- The integrity check result is visible on each delivered file (extends FR6)


## 5. High level design

![High level design](./diagrams/docbridge-schema-001.svg)

### Components Overview

| Component | Responsibility |
|---|---|
| Client (SPA) | Web app: shows the user's accessible destinations, maps files to them, calculates a SHA-256 checksum for each file in the browser, submits the job, then uploads each file straight to Azure Blob (staging), using the pre-signed URLs from the submission response. Shows statuses in real time and downloads files through short-lived URLs |
| Azure Static Web Apps | Serves the SPA's static files from its own origin, with a Content Security Policy, separately from the staged documents. Replaces the Azure CDN of earlier versions |
| API Management (Gateway) | Single public entry point for API requests. Validates the JWT on every route except login, token refresh and the public signing keys, applies rate limits (per IP on login, per user elsewhere) and CORS, and forwards requests to the services |
| Azure Container Apps | Hosts Auth Service, DocBridge API and the DMS Service, at least 2 replicas each, in a private network. Requests from outside come only through the Gateway. Its built-in ingress balances requests between replicas and replaces the Azure Load Balancer of earlier versions |
| Azure SignalR Service | Holds the clients' WebSocket connections and pushes job and task status changes to them; replaces the Web Socket API of earlier versions. Delivery AF publishes the statuses of deliveries. The other components that change a task status (Creator AF, Imp. AF, Timer AF, Dead-letter AF, DocBridge API on deletion) publish them the same way. The client negotiates through DocBridge API, which adds the connection only to the groups of jobs the user may see |
| Auth Service | The only component that handles passwords, and the only place where users exist. Lets an administrator create users with their teams, handles login and password changes, stores credentials, issues JWTs with the user ID, and publishes the signing keys the Gateway validates with. Issues client-credentials tokens with narrow scopes to services that work without a user (Delivery AF, the DMS Service, Auth Service itself) |
| DocBridge API | Accepts a submission: checks in the DMS that the user may upload to every destination, checks file type and size, stores the job as one record, sends its ID to the Jobs queue and returns the upload URLs. Issues a fresh upload URL on request. Serves job statuses and history, the SignalR negotiate and subscribe routes, and download URLs after a per-file access check. Accepts deletions from the submitter and from the DMS Service |
| DMS Service | The document platform (teams, binders, folders), one of the services in the private network, separated by region (DMS US, DMS EU), each with its own storage. It is the only source of permissions: it holds the members of each team and whether DocBridge is enabled for it. The client reads teams, binders and folders from it through the Gateway; DocBridge API checks access through its API with the user's JWT, and Delivery AF delivers files into it on behalf of the submitter with a service credential. The DMS sends DocBridge a delete request when a delivered document is deleted |
| Databases (Auth DB, DocBridge DB) | Azure Database for PostgreSQL Flexible Server, one database per service, reached through each service's Managed Identity; no cross-service joins, other services' data is read only through their APIs. Auth DB holds users, their credentials and sessions. DocBridge DB holds jobs, files, tasks and integrity records. The DMS keeps its own storage with teams, membership, binders, folders and documents. Outside Auth DB a user is only an ID |
| Jobs queue (Service Bus) | Holds job IDs until Creator AF picks them up |
| Creator Azure Function (Creator AF) | Reads a job and, under the job row lock, creates its tasks (one per file–destination pair) with the status "awaiting upload". Tasks whose file is already verified become "pending" and are sent to the Tasks queue after the commit |
| Azure Blob (staging) | Keeps uploaded files, encrypted with a customer-managed key, until 30 days after the job completes. Accepts files directly from the client through narrow user delegation SAS URLs and raises a BlobCreated event through Event Grid |
| Upload event queue (Service Bus) | Receives BlobCreated events from Event Grid and holds them until Imp. AF picks them up |
| Implementator Azure Function (Imp. AF) | Triggered by an upload event. Checks the file's size, its type by content and its SHA-256 against the submission, and records the blob's ETag. Then, under the job row lock, marks the file as verified and moves its awaiting tasks to "pending", sending them to the Tasks queue after the commit. A mismatch fails the file's tasks with a reason; a blob that arrives after the deadline or for a deleted file is deleted |
| Tasks queue (Service Bus) | Holds task IDs so each delivery is processed independently; also carries the delayed messages of scheduled retries |
| Delivery Azure Function (Delivery AF) | Claims one task (pending → in-progress), reads the file from staging with If-Match on the recorded ETag, verifies its checksum, delivers it to the DMS of the destination's region (US or EU) and records the result and the DMS document ID. Retries transient failures with backoff and fails permanent ones at once. When a file is deleted, removes its delivered copies from the DMS. Its concurrency is capped to protect the DMS API |
| Timer Azure Function (Timer AF) | Runs every 5 minutes and has three duties: fails the tasks of files that did not arrive before the upload deadline, with the reason "file was not uploaded"; re-sends jobs and tasks that were stored but never queued; deletes staged files 30 days after their job completed |
| Dead-letter queues and Dead-letter AF | Every queue (Jobs, Upload event, Tasks) has a dead-letter queue. A delivery is tried once and retried 3 times (4 attempts in total) before it fails with a reason. Service Bus dead-letters a message only after 10 deliveries, which catches crashes and poison messages. Dead-letter AF reads every dead-letter queue and writes a final status with a reason, so no failure is silent; an alert fires when any dead-letter queue is not empty |

## 6. User Flow

### US-1: Browse destinations

**Flow**
1. The user logs in. Auth Service issues a JWT, which the client sends with every request.
2. The user starts a new batch.
3. The client requests the user's teams from the DMS Service through the Gateway. Only teams with DocBridge enabled are returned.
4. The user expands a team, a binder or a folder. Each level loads on demand from the DMS Service, which checks at every level that the user is a member of the team.

**Expected outcome**
The user sees only the destinations they may access, in under 1 second for up to 50 teams. The user cannot select any other destination. A direct API request to such a destination, or a request without a valid JWT, is rejected.

![US-1 flow](./diagrams/us-1-browse-destinations.svg)

### US-2: Distribute a batch of documents

**Flow**
1. The user is logged in and has selected the destinations (see US-1).
2. The user attaches up to 100 files. Nothing is uploaded yet. The browser calculates a checksum for each file.
3. The user maps files to destinations (many-to-many).
4. The user submits the batch. The system checks the access and the files, creates the job, and confirms the submission in under 500 ms.
5. The system creates one task per file–destination pair. A task waits until its file is uploaded and verified.
6. The browser uploads the files directly to the staging store and shows the progress of each file.
7. When a file arrives, the system verifies it, and its tasks become ready for delivery.
8. Each task is delivered independently to its destination in the correct region. Transient failures are retried at least 3 times.
9. A task fails with a reason if its file does not arrive, fails verification, or cannot be delivered. The other tasks are not affected.

**Expected outcome**
The submission is confirmed in under 500 ms, regardless of the batch size. Every task ends as completed or failed, and every failure has a reason. One failed task never blocks the others.

![US-2 flow](./diagrams/us-2-distribute-a-batch.svg)

### US-3: Track deliveries

**Flow**
1. The user logs in and opens the list of jobs. Active and past jobs of the user's teams are shown.
2. The user opens a job. For each file and destination, the job shows the status of the task, the result of the integrity check, and the error reason if the task failed.
3. The statuses update in real time, without any action from the user.

**Expected outcome**
The user can see at a glance whether every file reached every destination. For every failure, the user can see which file, which destination, and what went wrong.

![US-3 flow](./diagrams/us-3-track-deliveries.svg)

### US-4: Retrieve a file

**Flow**
1. The user opens a job of their team.
2. The user selects a file and requests a download.
3. The system checks that the user is a member of at least one team the file was sent to, and provides the file.

**Expected outcome**
Any member of a team the file was sent to can download it, including a file submitted by a teammate. Users outside these teams cannot.

![US-4 flow](./diagrams/us-4-retrieve-a-file.svg)

### US-5: Delete a file

**Flow**
1. The user opens a job they submitted.
2. The user selects a file and deletes it.
3. The system removes the file everywhere. Unfinished tasks of the file fail with the reason "file deleted".

**Expected outcome**
Only the user who submitted a job can delete its files. A deleted file is removed everywhere, and completed tasks keep their status.

![US-5 flow](./diagrams/us-5-delete-a-file.svg)

## 7. Decisions with Architectural Impact

Every decision is recorded as an ADR in [docs/ADR](./ADR/README.md), with the alternatives that were weighed. The table gives the outcome in one line; the ADR is the source of truth.

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](./ADR/ADR-001-microservice-architecture.md) | Microservices (Auth Service, DocBridge API, workers) instead of a single application | Proposed |
| [ADR-002](./ADR/ADR-002-cloud-platform.md) | Azure, because the client's DMS already runs on .NET and DocBridge stays on the same stack | Proposed |
| [ADR-003](./ADR/ADR-003-worker-compute.md) | Workers run on Azure Functions, Flex Consumption plan | Proposed |
| [ADR-004](./ADR/ADR-004-http-services-hosting.md) | HTTP services run on Azure Container Apps, at least 2 replicas; its ingress replaces the Azure Load Balancer | Proposed |
| [ADR-005](./ADR/ADR-005-api-gateway.md) | API Management as the Gateway: JWT validation, rate limits, CORS | Proposed |
| [ADR-006](./ADR/ADR-006-service-storage.md) | Azure Database for PostgreSQL Flexible Server, one database per service | Proposed |
| [ADR-007](./ADR/ADR-007-asynchronous-delivery.md) | Two-stage queue: one Jobs message per submission, then one Tasks message per delivery; messages carry IDs only; every worker is idempotent | Proposed |
| [ADR-008](./ADR/ADR-008-direct-upload-submit-first.md) | Submit first, then upload straight to staging with user delegation SAS URLs returned in the submission response, after checks of access, file type (PDF, DOCX, XLSX, PNG, JPG) and size (≤ 1 GB); the submission is acknowledged in < 500 ms (p99) | Proposed |
| [ADR-009](./ADR/ADR-009-task-lifecycle.md) | Tasks start as "awaiting upload"; Creator AF and Imp. AF lock the job row, so whichever runs second moves the task to "pending"; the aggregate job status is derived from the tasks | Proposed |
| [ADR-010](./ADR/ADR-010-file-integrity.md) | SHA-256 is calculated in the browser, verified by Imp. AF and again at delivery; the blob is read with If-Match on its ETag; the result is recorded per task | Proposed |
| [ADR-011](./ADR/ADR-011-scheduled-work.md) | One Timer AF every 5 minutes: upload deadline (proposed 24 h, counted from submission), re-queueing, staging retention of 30 days after job completion | Proposed (deadline value open) |
| [ADR-012](./ADR/ADR-012-file-deletion.md) | Deletion marks the file deleted and fails its unfinished tasks with "file deleted", then removes every copy through a Removals queue; the submitter deletes through DocBridge API, the DMS Service through its own route with a service token | Proposed |
| [ADR-013](./ADR/ADR-013-real-time-status.md) | Real-time statuses through Azure SignalR Service in serverless mode, one group per job | Proposed |
| [ADR-014](./ADR/ADR-014-retry-and-dead-letter.md) | 1 attempt + 3 retries with backoff (1, 5, 15 min) for transient errors, immediate failure for permanent ones, and a Dead-letter AF that gives every dead-lettered message a final status | Proposed |
| [ADR-015](./ADR/ADR-015-direct-download.md) | Downloads through a read SAS valid for 120 seconds, issued after a per-file access check; 404 otherwise; every issued URL is logged | Proposed |
| [ADR-016](./ADR/ADR-016-dms-identity.md) | Users live only in Auth Service; the DMS owns membership and the DocBridge flag and stores only user IDs; DocBridge API forwards the user's JWT, workers use a scoped service credential on behalf of the submitter | Proposed |
| [ADR-017](./ADR/ADR-017-regions-and-data-residency.md) | A data plane per DMS region (US, EU) and a central control plane; file bytes never leave their region | Proposed |
| [ADR-018](./ADR/ADR-018-encryption-at-rest.md) | Customer-managed keys in Key Vault for staging and PostgreSQL | Proposed |
| [ADR-019](./ADR/ADR-019-spa-hosting.md) | The SPA is hosted on Azure Static Web Apps, separate from staging | Proposed |
| [ADR-020](./ADR/ADR-020-infrastructure-as-code-and-ci-cd.md) | Bicep and GitHub Actions with OIDC; dev and prod environments, prod deployments need approval | Proposed |

### To confirm with the client

Some decisions rest on assumptions that only the client can confirm:

- **Data residency (ADR-017).** Documents must stay in their DMS region, and file names may be stored centrally. If residency is not required, a single region is enough.
- **Deletion from the DMS (ADR-012).** When someone other than the submitter deletes a delivered document in the DMS, only that copy is removed, not the file everywhere.
- **Upload deadline (ADR-011).** Proposed value: 24 hours from submission.

## 8. Releases

The step-by-step breakdown, estimates and technical design live in the [Technical Design Document](./TDD-PAS-001.md). Estimates are in working days for one full-stack engineer, without contingency. The TDD also records where Release 1 differs from this Blueprint (TDD §1): DocBridge builds its own DMS Service and Auth Service, and Release 1 runs in one region.

| Release | Scope | Estimate |
|---|---|---|
| Release 1: Core | User creation by an administrator, login and token-based sessions; destination browsing filtered by real team membership; multi-file selection with direct-to-staging upload and per-file progress; file-to-destination mapping and one-action batch submission with instant acknowledgement; asynchronous, independent per-task delivery with automatic retries; job and task status tracking down to individual failure reasons; team-scoped file download directly from staging; file deletion (US-5); encrypted staging with 30-day post-completion retention. Auth Service and the DMS Service (with an admin UI) are built in this release; nothing is external | 90.5 days |
| Release 2 | Multi-region routing per destination; job cancellation; re-run of failed tasks in one action; richer delivery reporting (per-destination summaries, export); edge throttling per client organization; structured logging with correlation IDs across all services; advanced per-binder role-based access control; E2E and load tests | ~44 days (rough) |