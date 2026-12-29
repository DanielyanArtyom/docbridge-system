# ADR-009: Task lifecycle and the race between Creator AF and Imp. AF

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §2 Key Terminologies, §4 JS-4, §5 High level design, §6 US-4, US-7, ADR-006, ADR-007, ADR-008, ADR-011, ADR-012, ADR-014 |

## Context

A task is one file–destination pair. It is created by Creator AF from the Jobs queue (ADR-007), while its file is uploaded by the browser and verified by Imp. AF from the Upload event queue (ADR-008). The two happen independently: a small file can be uploaded and verified before Creator AF has even read the job, and both workers can run at the same moment.

A task goes on the Tasks queue only when both the task and its verified file exist, whichever happens last (Blueprint §2 Task lifecycle). This must happen exactly once per task, and a task must never be left waiting because each worker assumed the other would queue it. If Creator AF reads the file as unverified while Imp. AF, at the same moment, finds no tasks to queue, the task is stuck for good.

Other components change task status too: Delivery AF while delivering, Timer AF when the upload deadline passes (ADR-011), and DocBridge API when the submitter cancels a task (ADR-012). The user sees each task's status and an aggregate status of the job (JS-4).

The DocBridge database is PostgreSQL (ADR-006). The job is stored with the mapping of its files to destinations (ADR-007). Service Bus delivers each message at least once.

## Decision required

How do Creator AF and Imp. AF coordinate so that each task is queued exactly once, whichever runs first, and what are the task and job statuses?

## Alternatives evaluated

### 1. Lock the job row

Creator AF and Imp. AF each take a row lock on the job record before they change its tasks or files, so their transactions for one job run one after the other.

| Pros | Cons |
|---|---|
| Correct in any order: the worker that runs second always sees what the first one committed | Imp. AF runs for files of the same job wait for each other on one row, so the locked transactions must stay short |
| Plain SQL in PostgreSQL (`SELECT … FOR UPDATE`); no extra infrastructure | Messages are sent after the commit, so a crash between commit and send needs a recovery path |
| The same rule covers every other change to the tasks of a job: upload deadline, added and removed destinations | |
| Easy to reason about and to test | |

### 2. Serializable isolation

Both workers run their transactions at the `SERIALIZABLE` level; PostgreSQL aborts one of two conflicting transactions, and the worker retries it.

| Pros | Cons |
|---|---|
| No explicit locks: the database detects the conflict | Correct only if every writer uses serializable transactions and retries them; one forgotten code path breaks it |
| | Bursts (100 files of one job verified at once) cause many aborts and retries |
| | Harder to reason about and to test than an explicit lock |

### 3. Service Bus sessions per job

Job messages and upload events for one job go to one session-enabled queue with the job ID as session ID, so the broker hands them to one consumer at a time.

| Pros | Cons |
|---|---|
| The broker orders all work for a job; no locking in the database | Upload events come from Event Grid, which would need extra routing to set a session ID per job |
| | One consumer per session at a time: the files of a job are verified one by one, including reading up to 1 GB each for the checksum |
| | Merges the triggers of two workers into one queue, against the split in ADR-003 |

### 4. Imp. AF waits for the tasks

Imp. AF puts an upload event back on the queue until Creator AF has created the job's tasks; only Imp. AF queues tasks.

| Pros | Cons |
|---|---|
| Only one worker queues tasks | The moment Creator AF finishes is still a race: Imp. AF must read a "tasks created" flag consistently, which needs a lock anyway |
| | Every wait counts as a delivery attempt of the upload event, so a valid file can end up dead-lettered |
| | Adds latency before delivery starts |

## Decision

**Option 1: both workers lock the job row.**

An explicit lock on the job row is the simplest way to make the order of Creator AF and Imp. AF irrelevant: the second one always sees the first one's result. Serializable isolation (option 2) gets the same result only if every writer follows it, sessions (option 3) slow down verification and complicate routing, and waiting in Imp. AF (option 4) still needs a lock and risks dead-lettering valid files.

Specifics of the decision:

- **Task statuses and transitions.**

| From | To | When | Who |
|---|---|---|---|
| — | awaiting upload | Task created | Creator AF |
| — | cancelled | The submitter removes the destination before its task is created (ADR-012) | DocBridge API |
| — | failed | The tasks could not be created (ADR-014) | Dead-letter AF |
| awaiting upload | pending | Task exists and its file is verified | Creator AF or Imp. AF, whichever runs second |
| awaiting upload | failed | Upload deadline passed ("file was not uploaded"), or verification failed ("file failed verification: …") | Timer AF; Imp. AF or Creator AF, whichever runs second |
| awaiting upload | failed | The upload event could not be processed (ADR-014) | Dead-letter AF |
| awaiting upload, or pending with no delivery attempt yet | cancelled | The submitter removes the destination (US-7) | DocBridge API |
| pending | in-progress | A worker claims the task | Delivery AF |
| in-progress | completed | Delivered and verified at the destination | Delivery AF |
| in-progress | pending | Transient failure, retry scheduled (ADR-014) | Delivery AF |
| in-progress | pending | The claim expired because the worker crashed, and attempts are left (ADR-011) | Timer AF |
| pending, in-progress | failed | Permanent failure or retries exhausted (ADR-014) | Delivery AF, Dead-letter AF |
| in-progress | failed | The claim of the last attempt expired (ADR-011) | Timer AF |
| pending, in-progress | failed | The file was overwritten after verification (ADR-010) | Imp. AF |

  Completed, failed and cancelled are final.
- **Creator AF**, in one transaction: lock the job row, insert the missing tasks as awaiting upload, move the tasks of already verified files to pending, fail the tasks of files that already failed verification, mark the job's tasks as created, commit.
- **Imp. AF**, in one transaction: lock the job row, record the file as verified, move those of its tasks that already exist from awaiting upload to pending, commit. Tasks that do not exist yet are left to Creator AF. If the verification failed, record that and fail the awaiting tasks instead.
- **One rule for all changes to a job.** Timer AF (deadline, retention) and DocBridge API (destination changes) take the same job row lock. Delivery AF changes one task at a time with a conditional update on the task row and does not lock the job.
- **A claim expires.** When Delivery AF takes a task, it records until when the claim is valid and extends it while it works. If the worker crashes, the claim expires and the next delivery of the same message takes the task over. That message can also come too early, while the claim is still valid, and is then skipped. So Timer AF looks for expired claims and queues such tasks again (ADR-011). Without this, a crashed task would stay in-progress for good.
- **Short transactions.** No network calls inside a locked transaction: Imp. AF reads the blob and checks the checksum before it takes the lock, and messages are sent after the commit.
- **Queue after commit, with recovery.** After the commit, the worker sends one Tasks message per task it moved to pending and marks each as sent. Timer AF re-sends pending tasks that stayed unsent past a short grace period (ADR-011). A duplicate message is harmless, because Delivery AF claims a task with a conditional update (ADR-007).
- **Aggregate job status is derived, not stored.** It is calculated from task counts when read, and cancelled tasks are left out: *in progress* while the tasks are not created yet or any task is not final; *completed* when all tasks completed; *completed with failures* when some completed and some failed; *failed* when none completed and at least one failed; *cancelled* when all tasks are cancelled. Because it is never stored, it cannot drift from the tasks.

We knowingly accept that work on one job is serialized on its row, that every change to the tasks of a job must follow the lock rule, and that a recovery sweep is needed for the gap between commit and send.

## Ratified by

