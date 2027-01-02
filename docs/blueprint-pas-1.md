# PAS-001 - DocBridge Blueprint

| Field | Value |
|---|---|
| Document Type | Blueprint |
| Status | Draft |
| Last Updated | 02.01.2027 |

### Change Log

| Version | Changes | Date | Author |
|---|---|---|---|
| 1 | Initial Draft | 26.12.2026 | Artyom |
| 2 | Context (§2) rewritten for three services built by us; added High level design (§5) and User Flow (§6) | 26.12.2026 | Artyom |
| 3 | Added Definition of Done (§3) and Releases (§8); updated the high level diagram | 26.12.2026 | Artyom |
| 4 | Added US-7 Change destinations and the task status "cancelled" | 26.12.2026 | Artyom |
| 5 | Data ownership and calls between services moved from §5 to ADR-001; user flows checked against the previous Blueprint | 26.12.2026 | Artyom |
| 6 | Added diagrams of the user flows US-1 to US-7 | 26.12.2026 | Artyom |
| 7 | Auth Service puts the role of the user in the JWT, the Gateway checks it (§5.2, US-1, US-2); simplified the diagrams of the user flows | 28.12.2026 | Artyom |
| 8 | A hospital is a team; administrator role; automatic region; delivery failure rate counts only system failures; load and availability are design targets; no deletion of teams, binders and folders; name of the submitter in jobs | 28.12.2026 | Artyom |
| 9 | Proofreading: consistent terms and retry count, job statuses, upload deadline of 24 hours, Out of scope, JS-9 and JS-10, risk of large files | 28.12.2026 | Artyom |
| 10 | Explained the name Imp. AF | 28.12.2026 | Artyom |
| 11 | Added ADR-002 to ADR-022 to §7; updated the diagram of US-5 | 28.12.2026 | Artyom |
| 12 | The Gateway is our own service, not API Management (§5.2, §7) | 29.12.2026 | Artyom |
| 13 | Super administrators (§2, §5.2, US-2); Timer AF also handles crashed workers (§5.2) | 29.12.2026 | Artyom |
| 14 | Estimate of Release 1 (§8) | 29.12.2026 | Artyom |
| 15 | US-4: the confirmation returns a SAS link for each file (text and diagram) | 02.01.2027 | Artyom |
| 16 | User management moved to Release 3: US-2, JS-10, administrators, password change (§2, §5.2, §6, §8). In Release 1 users, teams, binders and folders come from the initial data | 02.01.2027 | Artyom |
| 17 | Documents are downloaded from the DMS, not through DocBridge (§2, §5.2, US-6, §7, §8) | 02.01.2027 | Artyom |
| 18 | US-7 and JS-9 moved to Release 3 together with the status "cancelled" (§2, §3, §5.2, §6, §8) | 02.01.2027 | Artyom |
| 19 | The status "cancelled" comes in Release 2 with job cancellation, US-7 uses it (§6, §8) | 02.01.2027 | Artyom |

---

## 1. Problem Statement

Clinical trial coordinators routinely need to upload the same set of documents to many destinations at once — for example, 10 regulatory documents that must land in 15 different binders across 5 hospitals, where each hospital is a separate team.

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
2. Map each file to one or more destinations (binders or folders of different teams)
3. Submit the whole batch in one action
4. Track the progress of every individual upload
5. Know exactly which uploads succeeded and which failed

DocBridge is a standalone web application that delivers files into the Document Management System (DMS) through its API.

## 2. Context

The client builds software for managing clinical trial documentation. Documents are kept in the DMS and downloaded from it. DocBridge sits in front of the DMS and only brings files into it, in bulk. Access is team-based: users only see and act on resources belonging to teams they are members of.

There are no external systems. We build all three parts ourselves. DocBridge is the name of the whole product; one of its services is DocBridge Service:

- **Auth Service**: who the user is
- **DMS Service**: teams, binders, folders and documents, and who may access them
- **DocBridge Service**: bulk delivery of files into the DMS

Documents are organized into a hierarchy:

```
Organization
  └── Region (e.g. US, EU)
        └── Team
              └── Binder
                    └── Folder (optional, can be nested)
                          └── Document
```

The DMS is designed to be deployed per region, and the region is carried on every destination, so routing can be added without a data migration. Release 1 runs a single deployment and works with one organization, so the region of a team is set automatically.

### Key Terminologies

| Term | Definition |
|---|---|
| Organization | A client company that has several hospitals, for example an insurance company with 5 hospitals; the top level of the hierarchy |
| Region | Where a team's documents are stored (US, EU) |
| Team | A hospital of the organization: the users who work there together in the system |
| Binder | A managed collection of documents of one team; holds documents directly and in folders |
| Folder | A section inside a binder or inside another folder |
| Document | A file that lives in the DMS hierarchy; before delivery it is called a "file" |
| Destination | A place where a file is delivered: a team's binder or any folder inside it |
| Submission (batch) | A set of files with assigned destinations, sent by the user in a single action; each submission creates one job |
| Submitter | The user who sent the submission |
| Job | A collection of tasks created from a single submission |
| Task | A single file-to-destination pair |
| Delivery | Delivery of one file to one destination; a synonym for task |
| Task lifecycle | **awaiting upload** (task created, its file has not yet arrived and been verified) → **pending** (file verified, task queued, no worker is delivering it; a task also returns here between retries) → **in-progress** (a worker has taken the task) → **completed** / **failed**; a task can also fail while awaiting upload |
| Aggregate job status | The status of the whole job, derived from its tasks. **In progress**: at least one task is not finished. The job completes when every task is completed or failed, and its status becomes **completed** (no failures), **completed with failures** (some completed, some failed) or **failed** (none completed) |
| Checksum | The SHA-256 hash of a file. The browser calculates it before submission; it is checked after the upload and again at delivery, to confirm the file arrived intact |
| Staging | Temporary encrypted blob storage for uploaded files. A file stays there until 30 days after its job completes |
| SAS link | A short-lived link that lets the browser upload one file to staging, or download one document from the storage of the DMS, directly |
| Worker | A background process that does one kind of work from a queue or on a schedule. Every worker is an Azure Function (AF) |

### Assumptions

- There are no external systems to integrate with: we build all components ourselves
- In Release 1 users, teams, binders, folders and team membership come from the initial data, in every environment; they cannot be changed in the app. Auth Service and the DMS Service themselves are complete: passwords, sign-in and access checks are real. Every user belongs to at least one team, and there is no public sign-up
- Access is decided by team membership only: a member of a team can see all its binders and folders and send files to them through DocBridge. There are no roles and no permissions per binder in Release 1
- Each worker works independently, without blocking or affecting the others
- A user can download only the documents of their teams. A file sent to several teams becomes a separate document in each of them

### Out of scope

Release 1 does not include:

- Browsing the documents of the DMS. A document is downloaded from the page of the job that delivered it
- User management in the app: creating and changing users, teams, binders and folders, and changing a password (Release 3)
- Changing the destinations of a job after its submission (Release 3)
- Deleting files, teams, binders and folders
- Sending emails
- Signing in through an external identity provider

## 3. Definition of Done

A user submits a batch of files to their destinations in one action, and the system accepts it at once without blocking them. Each file then reaches its destination independently of the others, and no file is ever lost silently: every delivery either completes or fails with a visible reason.

Release 1 is done when:

**Functionality**
- All Release 1 user flows (§6) work end to end and their expected outcomes are met
- A batch of 100 files to 20 destinations (2,000 deliveries) can be submitted, processed and tracked end to end
- The success metrics of Release 1 (§8) are met

**Reliability**
- Transient failures are retried 3 times (4 attempts in total) before a delivery is marked as failed
- No delivery ends without a final status, and every failed one has a reason
- The system is designed for 90,000 deliveries per day, 200 concurrent users and 99.9% availability. These are design targets: Release 1 is accepted on the batch of 2,000 deliveries above, and the load test comes in Release 2

**Security**
- Every API endpoint except sign-in, session refresh and the public signing keys rejects unauthenticated requests
- Users can access only the jobs and files allowed by §6
- Files are encrypted at rest using a cloud key management service
- File integrity is verified from upload to delivery
- No secrets are stored in source code
- Staged files are deleted 30 days after job completion

**Operability**
- Deployment to the cloud is fully automated, with no manual steps beyond the initial credentials setup
- All configuration comes from environment variables or a secrets manager
- All three services run locally with `docker compose` against emulated or dev cloud resources

## 4. Job Stories

### JS-1: See only accessible destinations

**When** I choose where to send documents, **I want to** see only the binders I have access to, **so I can** be sure no document lands in another team's binder.

### JS-2: Map files to destinations in one session

**When** a set of documents must go to several destinations, **I want to** assign each file to one or more destinations in one session, **so I can** avoid repeating the same upload.

### JS-3: Submit without blocking main UI

**When** I submit a large batch, **I want** the system to accept it right away, **so I can** get back to my work while the files are delivered.

### JS-4: Track every delivery

**When** I have submitted a batch, **I want to** see the status of each file in each destination, **so I can** confirm the documents arrived without checking each binder.

### JS-5: Understand why a delivery failed

**When** a delivery fails, **I want to** see the reason, **so I can** fix the problem instead of guessing.

### JS-6: Check an old job

**When** a teammate asks whether a past job was delivered, **I want to** open it and see the status of each file, **so I can** answer with confidence.

### JS-7: Get a file my teammate submitted

**When** I need a teammate's file and they are not available, **I want to** download it myself, **so I can** keep working.

### JS-8: Prove a document arrived intact

**When** an auditor asks for proof that a delivered document is the one I submitted, **I want to** show a record that the files match, **so I can** give evidence instead of my word.

### JS-9: Change destinations after submission (Release 3)

**When** I notice that a submitted file has to go to another binder, or was sent to a wrong one, **I want to** add or remove its destinations, **so I can** fix the batch without uploading the file again.

### JS-10: Give a new colleague access (Release 3)

**When** a new colleague joins a hospital, **I want to**, as an administrator, create their account together with their teams, **so they can** start working right after the first sign-in.

## 5. High level design

The system is three services: Auth, DMS and DocBridge. Which service owns which data, and which calls between them are allowed, is decided in [ADR-001](./ADRs/ADR-001-service-boundaries.md).

### 5.1 Diagram

![High level design](./Diagrams/docbridge-schema-001.svg)

### 5.2 Components Overview

**Shared entry**

| Component | Responsibility |
|---|---|
| Client (SPA) | The web app. Shows destinations, maps files to them, calculates a SHA-256 checksum of each file in the browser, submits the job, uploads files straight to staging and shows statuses in real time |
| Static Web Apps | Serves the static files of the SPA |
| Gateway | Our own small service. Single public entry point for API requests. Validates the JWT, applies rate limits and CORS, and routes each request to the service that owns the data. Holds no business logic |

**Auth Service**

| Component | Responsibility |
|---|---|
| Auth Service | The only component that handles passwords. Signs users in, issues JWTs and service tokens. Does not know what a user may access |
| Auth storage | Users, their credentials and sessions |

**DMS Service**

| Component | Responsibility |
|---|---|
| DMS Service | The only source of permissions. Serves the tree of teams, binders and folders, filtered by team membership. Receives delivered files, checks the submitter's access and the SHA-256 of the received bytes, then stores the document. Gives a member of the team a short-lived link to download a document |
| DMS storage | Teams, membership, binders, folders and document records, plus the document files. The browser downloads a document directly, but only with a short-lived link issued by the DMS Service |

**DocBridge Service**

| Component | Responsibility |
|---|---|
| DocBridge API | Accepts a submission: asks the DMS whether the user may use every destination, checks file types and sizes, stores the job, puts its ID in the Jobs queue and returns upload links. Serves jobs and statuses. Never serves teams, binders, folders or documents |
| DocBridge storage | Jobs with the name of the submitter, files, tasks and integrity results |
| Azure Blob (staging) | Keeps uploaded files encrypted until 30 days after the job completes. The browser uploads to it directly, but only with a short-lived link issued by DocBridge API |
| Jobs queue | Holds job IDs until Creator AF picks them up |
| Creator AF | Creates the tasks of a job, one per file–destination pair |
| Upload event queue | Holds "file has arrived" events from staging |
| Imp. AF (Implementation Azure Function) | Verifies an uploaded file against the submission (size, type, SHA-256), then queues its tasks. A mismatch fails the tasks of that file with a reason |
| Tasks queue | Holds task IDs, so each delivery is processed independently |
| Delivery AF | Reads the file from staging, checks it and sends it to the DMS Service. Retries a transient failure 3 times before the task fails; a permanent failure fails the task at once. Both give a reason |
| Timer AF | Fails the tasks of files that did not arrive within 24 hours of the submission, re-queues jobs and tasks that were stored but never queued, finishes the work of crashed workers, and deletes staged files 30 days after the job completes |
| Dead-letter queues and Dead-letter AF | Give every message that could not be processed a final status with a reason, so no failure is silent |
| SignalR Service | Pushes status changes to the client. A user receives updates only for the jobs they may see |

## 6. User Flow

| Flow | Services | Covers |
|---|---|---|
| US-1: Sign in | Auth | Prerequisite for every story |
| US-2: Set up teams and users (Release 3) | DMS, Auth | JS-10 |
| US-3: Browse destinations | DMS | JS-1 |
| US-4: Distribute a batch of documents | DocBridge, DMS | JS-2, JS-3, JS-8 |
| US-5: Track deliveries | DocBridge, DMS | JS-4, JS-5, JS-6, JS-8 |
| US-6: Retrieve a file | DMS | JS-7 |
| US-7: Change destinations (Release 3) | DocBridge, DMS | JS-9 |

US-2 and US-7 are planned for Release 3; until then the result of US-2 comes from the initial data. File deletion is part of Release 2.

### US-1: Sign in

**Flow**
1. The user enters their email and password. In Release 1 both come from the initial data.
2. Auth Service checks them and issues a JWT, which the client sends with every request.

**Expected outcome**
A signed-in user can work with DocBridge. A wrong password or a disabled user is rejected. There is no public sign-up.

![US-1 flow](./Diagrams/us-1-sign-in.svg)

### US-2: Set up teams and users (Release 3)

An **administrator** is a user with the administrator role: they manage users, teams, binders and folders, but the role gives no access to jobs and files. A **super administrator** is one of two administrators who exist from the start and always keep the role.

**Flow**
1. The administrator signs in and opens the admin section.
2. The administrator creates a team and turns DocBridge on for it, then creates its binders and nested folders. The DMS Service stores them and sets the region of the team automatically. Teams, binders and folders can be renamed later.
3. The administrator creates a user: name, email, first password and at least one team (an administrator can be created without a team). Auth Service stores the user and adds them to the teams in the DMS Service. The user can sign in only after both steps succeed, and can change their password at any time.
4. Later, the administrator can add the user to other teams, remove them from a team, set a new password, disable them, give them the administrator role or take it away. Only another super administrator can disable a super administrator or set a new password for them, and nobody can take their role away. A user cannot be removed from their last team: to close access completely, the administrator disables the user.

**Expected outcome**
Every new user, except an administrator, belongs to at least one team and right after the first sign-in sees the binders of their teams that have DocBridge enabled. Only an administrator can open the admin section or call its API: the Gateway checks the administrator role in the JWT on every admin request.

![US-2 flow](./Diagrams/us-2-set-up-teams-and-users.svg)

### US-3: Browse destinations

**Flow**
1. The user is signed in (see US-1) and starts a new batch.
2. The client requests the user's teams from the DMS Service. Only teams with DocBridge enabled are returned.
3. The user expands a team, a binder or a folder. Each level loads on demand, and the DMS Service checks the team membership at every level.

**Expected outcome**
The user sees only the destinations of their teams, in under 1 second for up to 50 teams, and cannot select any other. A direct API request to another team's destination, or a request without a valid JWT, is rejected.

![US-3 flow](./Diagrams/us-3-browse-destinations.svg)

### US-4: Distribute a batch of documents

**Flow**
1. The user selects destinations (see US-3) and attaches files. Nothing is uploaded yet. The browser calculates a checksum of each file.
2. The user maps files to destinations (many-to-many) and submits the batch.
3. DocBridge API asks the DMS Service whether the user may use every destination, and checks the file types and sizes. If any check fails, the whole batch is rejected.
4. DocBridge API stores the job and confirms the submission in under 500 ms, returning a SAS link for each file. The user can go on working in the app.
5. DocBridge Service creates one task per file–destination pair. A task waits until its file is uploaded and verified.
6. The browser uploads the files directly to staging with these links and shows the progress of each file. The tab must stay open until the upload ends.
7. When a file arrives, DocBridge Service verifies it, and its tasks become ready for delivery.
8. Each task is delivered independently, and transient failures are retried 3 times. The DMS Service checks the submitter's access again, verifies the checksum and stores the document.
9. A task fails with a reason if its file does not arrive within 24 hours of the submission, fails verification or cannot be delivered. The other tasks are not affected.

**Limits**
Up to 100 files and 20 destinations per batch (2,000 tasks). PDF, DOCX, XLSX, PNG and JPG files up to 1 GB each.

**Expected outcome**
The submission is confirmed in under 500 ms, regardless of the batch size. Every task ends as completed or failed, and every failure has a reason.

![US-4 flow](./Diagrams/us-4-distribute-a-batch.svg)

### US-5: Track deliveries

**Flow**
1. The user opens the list of jobs. It shows active and past jobs that the user submitted or that have at least one destination in their teams. Each job shows the name of its submitter, as it was at submission.
2. The user opens a job. For each file and destination it shows the task status, the result of the integrity check, and the reason if the task failed.
3. The statuses update in real time, without any action from the user.

**Expected outcome**
The user can see at a glance whether every file reached every destination. For every failure, they see which file, which destination and what went wrong. Whoever may see a job sees all of it, including its destinations in other teams; downloading a file has a stricter rule (US-6). Jobs and the results of integrity checks are not deleted and stay available after the files leave staging.

![US-5 flow](./Diagrams/us-5-track-deliveries.svg)

### US-6: Retrieve a file

**Flow**
1. The user opens a job (see US-5) and requests a download of a file that was delivered to one of their teams.
2. The DMS Service checks that the user is a member of the team the document belongs to.
3. The DMS Service returns a SAS link, and the browser downloads the document directly from the storage of the DMS.

**Expected outcome**
Any member of a team the file was delivered to can download it, including a file submitted by a teammate, even if it was also sent to other teams. For everyone else it looks as if it does not exist. There is no time limit: the document stays in the DMS after the file leaves staging. A file that was not delivered cannot be downloaded.

![US-6 flow](./Diagrams/us-6-retrieve-a-file.svg)

### US-7: Change destinations (Release 3)

A removed destination gets the final status **cancelled**, which comes in Release 2 with job cancellation.

**Flow**
1. The user opens a job they submitted and selects a file that is verified and still in staging, or is waiting to be uploaded.
2. **Add.** The user picks new destinations (see US-3). DocBridge API asks the DMS Service whether the user may use each of them, then adds new tasks to the same job. If the file is already verified, they are ready for delivery at once.
3. **Remove.** The user removes a destination whose delivery has not started: its task is awaiting upload, or pending with no delivery attempt yet. The task becomes cancelled and stays in the job history.
4. Adding a destination to a completed job makes it active again. The 30 days of staging are counted anew from the moment the job completes again.

**Rules**
- Only the submitter can change destinations. Members of the destination teams can still see the job and download the documents delivered to their teams.
- DocBridge API enforces every rule itself, whatever the interface shows. If a delivery starts while the user is removing it, the request is rejected and the delivery goes on.
- The limits of US-4 still apply to the whole job.
- A delivered document cannot be taken back by removing its destination.
- A cancelled task is not a failure and is left out of the delivery failure rate completely. A job whose tasks are all cancelled is shown as cancelled.

**Expected outcome**
The submitter can send a staged file to more destinations without uploading it again, and stop a delivery that has not started. The job keeps the full history of the file.

![US-7 flow](./Diagrams/us-7-change-destinations.svg)

## 7. Decisions with Architectural Impact

Every decision is recorded as an ADR, with the alternatives that were weighed.

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](./ADRs/ADR-001-service-boundaries.md) | Three services (Auth, DMS, DocBridge); every entity has one owner, and only the listed calls between services are allowed | Proposed |
| [ADR-002](./ADRs/ADR-002-cloud-platform.md) | Azure, because the team writes .NET | Proposed |
| [ADR-003](./ADRs/ADR-003-worker-compute.md) | Workers run on Azure Functions, Flex Consumption plan | Proposed |
| [ADR-004](./ADRs/ADR-004-http-services-hosting.md) | The three HTTP services run on Azure Container Apps, which also balances the load | Proposed |
| [ADR-005](./ADRs/ADR-005-api-gateway.md) | The Gateway checks the JWT, and the services verify it too. It is our own gateway, built on YARP | Proposed |
| [ADR-006](./ADRs/ADR-006-service-storage.md) | PostgreSQL, one database per service on one shared server | Proposed |
| [ADR-007](./ADRs/ADR-007-asynchronous-delivery.md) | Two queues: one message per job, then one message per task | Proposed |
| [ADR-008](./ADRs/ADR-008-direct-upload-submit-first.md) | The job is submitted first, then the browser uploads files directly to staging | Proposed |
| [ADR-009](./ADRs/ADR-009-task-lifecycle.md) | Task statuses; every change to the tasks of a job locks the job row | Proposed |
| [ADR-010](./ADRs/ADR-010-file-integrity.md) | SHA-256 from the browser, checked after the upload and at delivery | Proposed |
| [ADR-011](./ADRs/ADR-011-scheduled-work.md) | One Timer AF for the upload deadline, lost messages and the 30-day retention | Proposed |
| [ADR-012](./ADRs/ADR-012-change-destinations.md) | Release 3: added destinations go through the Jobs queue again; a removed one is cancelled in the database if its delivery has not started | Proposed |
| [ADR-013](./ADRs/ADR-013-real-time-status.md) | Azure SignalR Service in serverless mode; DocBridge API decides who receives which updates | Proposed |
| [ADR-014](./ADRs/ADR-014-retry-and-dead-letter.md) | 3 retries with growing delays; Dead-letter AF gives every failed message a final status | Proposed |
| [ADR-015](./ADRs/ADR-015-direct-download.md) | The DMS Service gives a link that is valid for 120 seconds; the browser downloads the document directly from its storage | Proposed |
| [ADR-016](./ADRs/ADR-016-users-and-access.md) | One user in Auth Service; the DMS owns team membership and decides access. User management comes in Release 3 | Proposed |
| [ADR-017](./ADRs/ADR-017-regions-and-data-residency.md) | Release 1 runs in one region; every destination carries its region | Proposed |
| [ADR-018](./ADRs/ADR-018-encryption-at-rest.md) | Files and databases are encrypted with our own keys in Key Vault | Proposed |
| [ADR-019](./ADRs/ADR-019-spa-hosting.md) | The SPA is served by Azure Static Web Apps, apart from staging | Proposed |
| [ADR-020](./ADRs/ADR-020-infrastructure-as-code-and-ci-cd.md) | Bicep and GitHub Actions; migrations run inside our network | Proposed |
| [ADR-021](./ADRs/ADR-021-file-transfer-to-dms.md) | Delivery AF sends the file to the DMS API in one request | Proposed |
| [ADR-022](./ADRs/ADR-022-network-boundaries.md) | Services and databases are private; file storage and queues are public and protected by identity | Proposed |

## 8. Releases

### Release 1: Core pipeline

| Field | Value |
|---|---|
| Target Date | TBD |
| Status | Planned |
| Total Estimate | 84.5 working days of one engineer ([TDD §5](./TDD-PAS-001.md#5-release-1)) |

**Scope**

- Login and token-based sessions
- Users, teams, binders, folders and team membership from the initial data, in every environment
- Destination browsing filtered by real team membership
- Multi-file selection with direct-to-staging upload and per-file progress
- File-to-destination mapping and one-action batch submission with instant acknowledgment
- Asynchronous, independent per-task delivery with automatic retries
- Job and task status tracking down to individual failure reasons
- Team-scoped document download, direct from the storage of the DMS
- Encrypted staging with 30-day post-completion retention

**Dependencies**

None external. Auth Service and the DMS Service are built as part of this release.

**Success Metrics**

| Metric | Target | How we measure |
|---|---|---|
| Job submission latency | p99 < 500 ms regardless of batch size | Submission API response time |
| No silent file loss | 0 undetected failures | Every failed task surfaces in the status view; dead-letter queue depth stays at 0 under normal operation |
| Delivery failure rate | ≤ 0.1% under normal conditions | Tasks of verified files that failed because of the system / all finished tasks of verified files, over a rolling window. Files that were not uploaded or failed verification and access refusals are not failures |
| Destination browser load time | < 1 s for users with ≤ 50 teams | Time to interactive on first browse |
| Partial failure isolation | A failed task does not block the others | Integration test: kill one delivery, assert the others complete |
| End-to-end pipeline | A full batch completes in local and cloud environments | Smoke test: N files × M destinations → all tasks completed |

**Risks**

| Risk | Mitigation |
|---|---|
| Fan-out spike: a single submission creating 2,000 tasks could overwhelm downstream processing | The queue absorbs the spike; workers scale horizontally and pull at their own pace |
| Duplicate deliveries: queue redelivery could deliver the same file twice to the same destination | Workers and the DMS treat delivery as idempotent per task |
| Large files: a 1 GB file has to reach the DMS within the 240-second request limit of the hosting platform, which takes at least 4.2 MB/s | Test the delivery of a 1 GB file early, before the rest of the pipeline is built |
| Abandoned upload: a user closes the tab mid-upload, leaving tasks whose files never arrive | An upload deadline of 24 hours fails exactly those tasks with a specific reason; tasks whose files did arrive complete normally |

### Release 2: Operational maturity

| Field | Value |
|---|---|
| Target Date | TBD |
| Status | Planned |

High-level only; details after Release 1 learnings.

**Candidate themes**

- Multi-region routing per destination
- Load test against the design targets of §3
- File deletion everywhere, including the delete request from the DMS to DocBridge
- Job cancellation, which adds the final status "cancelled" to tasks and jobs
- Re-run of failed tasks in one action
- Richer delivery reporting (per-destination summaries, export)
- Edge throttling tuned per client organization
- Structured logging with correlation IDs across all services
- Advanced per-binder role-based access control

### Release 3: User management and change of destinations

| Field | Value |
|---|---|
| Target Date | TBD |
| Status | Optional, if we get to it |

Replaces the initial data with management in the app, and lets the submitter correct a job.

**Candidate themes**

- Admin section: create and rename teams, binders and folders, manage team members and users (US-2)
- Administrator role and super administrators
- Password change by the user
- Adding and removing destinations of a submitted job (US-7)
