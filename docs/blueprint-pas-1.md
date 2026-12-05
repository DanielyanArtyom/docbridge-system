# PAS-001 - DocBridge Blueprint

| Field | Value |
|---|---|
| Document Type | Blueprint |
| Status | Draft |
| Last Updated | 05.12.2026 |

### Change Log

| Version | Changes | Date | Author |
|---|---|---|---|
| 1 | Initial Draft | 02.12.2026 | Artyom |
| 2 | Updated Diagrams and  Added User Stories | 05.12.2026 | Artyom |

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
- There is no user without any team. He should be assigned in a sign up stage
- User may have an access to a binder, so he could read or upload in the document. Depends on his permission list
- Each worker works independtly, without blocking or affecting to others
- User can download only his teams files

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
- A user sees every job whose destinations are in binders they have access to, including jobs submitted by teammates, since binder content is shared within the team (FR3, FR7, FR8)
- A past job shows the final status of every delivery and the reason for each failure (FR5, FR6)

### JS-7: Get a file my teammate submitted

**When** I need a teammate's file and they are not available, **I want to** download it myself, **so I can** keep working.

**Acceptance criteria:**
- Any member of the submitter's team can download files from that job (FR7, FR8)
- Users outside the team receive 404, so the file's existence is not revealed (FR7, NFR Security)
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
| Client (SPA) | Web app: shows the user's accessible destinations, maps files to them, calculates a checksum for each file, submits the job, uploads files straight to Blob Storage with the pre-signed URLs returned on submit, and shows statuses |
| Azure CDN | Serves the static SPA files to the client; updated after CI/CD |
| Gateway | Single public entry point for all API requests from the client |
| Web Socket API | Pushes job and task status changes to the client in real time |
| Azure Load Balancer | Internal load balancer; routes API traffic from the Gateway to the right service |
| Auth Service | Handles sign-up and login, stores credentials, issues JWTs |
| DMS Service | The client's document platform (teams, binders, folders), separated by region; DocBridge reads destinations from it and delivers files into it through its API; sends DocBridge a delete request when a document is deleted |
| DocBridge API | Accepts a submission, checks access, file type, and size, puts the job on the Jobs queue, and returns pre-signed upload URLs for its files; serves job statuses, history, and file downloads, and deletes a file everywhere, on a user's request (staged files) or on a delete request from the DMS Service (delivered documents) |
| Storages (Auth, DMS, DocBridge) | Each service owns its own storage; no cross-service joins — other services' data is read only through their APIs. DocBridge storage holds jobs and tasks |
| Azure Blob | Keeps uploaded files encrypted at rest until delivery is done; accepts files directly from the client; raises an event on the Upload event queue after a successful upload |
| Upload event queue (Azure Service Bus) | Holds events about completed file uploads until the Implementator Function picks them up |
| Implementator Azure Function (Imp. AF) | Triggered by an upload event; verifies the uploaded file's checksum, marks the file as verified in DocBridge storage, and puts the tasks of that file on the Tasks queue |
| Jobs queue (Azure Service Bus) | Holds submitted jobs until the Creator Function picks them up |
| Creator Azure Function (Creator AF) | Reads a job and creates its tasks (one per file–destination pair) in DocBridge storage with the status "awaiting upload"; puts a task on the Tasks queue only if its file is already verified |
| Tasks queue (Azure Service Bus) | Holds tasks so each one is processed independently of the others |
| Delivery Azure Function (Delivery AF) | Fetches one file from Blob, verifies its checksum, delivers it to one destination, updates the task in DocBridge storage, and pushes the status to the Web Socket API |
| Timer Azure Function (Timer AF) | Runs on a schedule; fails the tasks of files that did not arrive before the upload deadline, with the reason "file was not uploaded" |
| Dead-letter queues (Upload event / Tasks / Jobs) | Receive messages that failed after 3 attempts, so every failure gets a final status and a reason |

## 6. User Flow

### US-1: Browse destinations

**Flow**
1. The user logs in. Auth Service issues a JWT, which the client sends with every request.
2. The user starts a new batch.
3. The client requests the user's teams from DocBridge API. Only teams with DocBridge enabled are returned.
4. The user expands a team. Its binders and folders load on demand, and only those the user may access are shown.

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
3. The system checks that the user is a member of the team and provides the file.

**Expected outcome**
Any member of the team can download a file submitted by a teammate. Users outside the team cannot.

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

> Working list. Each item will become an ADR and be moved here.

| # | Decision | Status |
|---|---|---|
| 1 | DocBridge API returns pre-signed upload URLs (SAS) in the response to a submission, after checking access, file type (PDF, DOCX, XLSX, PNG, JPG), and size (≤ 1 GB); the client then uploads straight to Blob | Decided |
| 2 | Creator AF creates tasks with the status "awaiting upload". A task is put on the Tasks queue as soon as both the task and its verified file exist: Imp. AF does it when a file is verified, Creator AF does it if the file is already verified | Decided |
| 3 | The user who submitted a job can delete its files at any time, whether a file is still in staging or already delivered. A staged file is deleted through a separate DocBridge API route; for a delivered document the request goes from the DMS Service to DocBridge API. Either way DocBridge removes the file everywhere. A task still in flight is marked failed with the reason "file deleted" | Decided |
| 4 | Upload deadline: a Timer AF fails the tasks of files that did not arrive in time, with a reason. The deadline value is to be defined | Decided (value open) |
| 5 | Submit-first flow (attach → map → submit → upload): the browser calculates checksums before submit, the API acknowledges the submission in < 500 ms (p99), and the files are uploaded afterwards with per-file progress | Decided |

## 8. Releases