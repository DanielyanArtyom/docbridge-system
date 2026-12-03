# PAS-001 - DocBridge Blueprint

| Field | Value |
|---|---|
| Document Type | Blueprint |
| Status | Draft |
| Last Updated | 02.12.2026 |

### Change Log

| Version | Changes | Date | Author |
|---|---|---|---|
| 1 | Initial Draft | December 2026 | Artyom |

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
| Job | A collection of tasks created from a single submission |
| Task | A single file-to-destination pair |
| Task lifecycle | **pending** (task created, no worker has picked it up yet) → **in-progress** (a worker has taken the task) → **completed** / **failed** |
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
- All acceptance criteria of job stories JS-1 to JS-8 are met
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

**When** I'm choosing where to send documents,
**I want to** see only the binders I have access to,
**so I can** be sure no document ever lands in another team's binder.

**Acceptance criteria:**
- The destination browser lists only the teams the user is a member of, with their binders and nested folders (FR1, FR7)
- It loads in < 1 s for a user with access to up to 50 teams (NFR Performance)
- A submission targeting a destination outside the user's teams is rejected, even if sent directly to the API (FR7, NFR Security)

### JS-2: Map files to destinations in one session

**When** I have a set of documents that must go to several destinations,
**I want to** assign each file to one or more destinations in a single session,
**so I can** avoid repeating the same upload and avoid mixing up which file went where.

**Acceptance criteria:**
- One file can be assigned to many destinations, and one destination can receive many files (FR2)
- Up to 100 files and 20 destinations per submission, up to 2,000 file–destination pairs (NFR Scale)
- Only PDF, DOCX, XLSX, PNG and JPG files up to 1 GB are accepted (NFR Scale)
- The UI stays responsive while files are being selected and uploaded (NFR Performance)

### JS-3: Submit without waiting

**When** I submit a large batch of documents,
**I want** the system to accept it right away, without making me wait for the uploads,
**so I can** get back to my work while the files are being delivered.

**Acceptance criteria:**
- Submission is acknowledged in < 500 ms at p99, regardless of batch size (FR3, NFR Performance)
- The user sees a confirmation that the job was accepted (FR3)
- The new job appears in the user's list of active jobs (FR3)

### JS-4: Track every delivery

**When** I've submitted a batch,
**I want to** see the status of each file in each destination,
**so I can** tell the sites their documents have arrived without checking each binder by hand.

**Acceptance criteria:**
- Every file–destination pair has its own status: pending, in-progress, completed or failed (FR4, FR5)
- The job shows an aggregate status derived from its tasks (FR5)
- Statuses update automatically, without reloading the page (FR5)
- One failed delivery never blocks or cancels the others in the same job (FR4, NFR Reliability)

### JS-5: Understand why a delivery failed

**When** a delivery fails,
**I want to** see the reason,
**so I can** fix the problem instead of guessing what went wrong.

**Acceptance criteria:**
- Transient failures are retried automatically, at least 3 times, before the task is marked as failed (NFR Reliability)
- A failed task shows the reason with enough detail to understand what went wrong (FR6, NFR Reliability)
- No failure is silent: every failed delivery is recorded and visible on its job (NFR Reliability)

### JS-6: Check an old job

**When** a teammate asks me whether a job from last week was delivered successfully,
**I want to** open that job and see the status of each file in each destination,
**so I can** give a confident answer without checking each binder by hand.

**Acceptance criteria:**
- Users can see both active and past jobs (FR3)
- A user sees every job whose destinations are in binders they have access to, including jobs submitted by teammates, since binder content is shared within the team (FR3, FR7, FR8)
- A past job shows the final status of every delivery and the reason for each failure (FR5, FR6)

### JS-7: Get a file my teammate submitted

**When** I need a file my teammate submitted and they are not available,
**I want to** download it myself,
**so I can** keep working without waiting for them.

**Acceptance criteria:**
- Any member of the submitter's team can download files from that job (FR7, FR8)
- Users outside the team receive 404, so the file's existence is not revealed (FR7, NFR Security)
- The download goes directly from storage, not through the application servers (FR8)
- Files remain available for 30 days after the job completes, then are deleted by lifecycle policy (NFR Security)

### JS-8: Prove a document arrived intact

**When** an auditor asks me to prove that the document in a site's binder is exactly the one I submitted,
**I want to** show a record that the delivered file matches the file I uploaded,
**so I can** give the auditor evidence rather than just my word.

**Acceptance criteria:**
- A checksum is recorded on upload and verified on delivery; a mismatch fails the task (FR6, NFR Security)
- The integrity check result is visible on each delivered file (extends FR6)


## 5. High level design

See [High level design diagram](https://app.eraser.io/workspace/bqVHCauNITyLXKuPNVPR?origin=share)

![High level design](./diagrams/docbridge-schema-001.png)


### Components Overview

| Component | Responsibility |
|---|---|
| Gateway | Single entry point for all API requests from the client |
| WebSocket | Pushes job and task status changes to the client in real time |
| Azure Load Balancer | Routes API traffic inside the network to the right service |
| Auth Service | Handles sign-up and login, stores credentials, issues JWTs |
| DMS Service | The client's document platform (teams, binders, folders); DocBridge reads destinations from it and delivers files into it through its API |
| DocBridge Service | Accepts a submission, checks access, creates the job, and serves job statuses, history, and file downloads |
| Notification Service | Receives task and job results, updates job status, and notifies users through the WebSocket |
| Databases (Auth, DMS, DocBridge) | Each service owns its own database; no cross-service joins — other services' data is read only through their APIs |
| Blob Storage | Keeps uploaded files encrypted at rest until delivery is done; encryption is enforced on every write |
| Jobs queue (Azure Service Bus) | Holds submitted jobs until the Job Function picks them up |
| Job Azure Function | Takes a job and splits it into tasks, one per file–destination pair |
| Tasks queue (Azure Service Bus) | Holds tasks so each one is processed independently of the others |
| Task Azure Function | Delivers one file to one destination and reports the result |
| Dead-letter queues (Job / Task Failures) | Receive messages that failed after 3 attempts, so every failure gets a final status and a reason |

## 6. User Flow

## 7. Decisions with Architectural Impact

## 8. Releases