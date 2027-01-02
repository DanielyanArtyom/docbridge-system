# ADR-012: Changing destinations after submission

| Field | Value |
|---|---|
| Status | Proposed; planned for Release 3 |
| Date | 02.01.2027 |
| Related | Blueprint PAS-001 §2 Key Terminologies, §4 JS-9, §5 High level design, §6 US-4, US-7, ADR-001, ADR-006, ADR-007, ADR-009, ADR-011, ADR-013, ADR-014, ADR-015 |

This number used to belong to a draft about file deletion, which was never accepted. Deletion is part of Release 2 and will get a new number.

**Not built in Release 1.** Release 1 has no way to change the destinations of a submitted job and no status "cancelled". The design is kept here for Release 3.

## Context

After a submission, the submitter can still correct it: send a file to more destinations, or remove a destination whose delivery has not started (JS-9, US-7). The file is not uploaded again. New deliveries belong to the same job, and removed ones stay in its history as cancelled.

By that moment the job is already moving. The mapping of files to destinations is stored with the job, and Creator AF turns it into tasks (ADR-007). A task may not exist yet, may wait for its file, may wait in the Tasks queue, or may be on its way to the DMS. Several components change the same job at the same time: DocBridge API, Creator AF, Imp. AF, Delivery AF and Timer AF (ADR-009).

A Tasks message holds only the ID of a task. Service Bus cannot delete one chosen message from a queue, so the message of a removed destination stays there.

The limits of a batch still hold for the whole job: up to 100 files and 20 destinations. The DMS decides who may use a destination (ADR-001).

## Decision required

How are destinations added to and removed from a job that is already being processed, so that no delivery is lost, doubled or both cancelled and delivered?

## Alternatives evaluated

### 1. Change the job, and let the same workers apply the change

Adding: DocBridge API adds the destinations to the job record and sends the job ID to the Jobs queue again. Creator AF creates only the missing tasks. Removing: DocBridge API changes the status of the task in the database, and the worker checks the status before it delivers.

| Pros | Cons |
|---|---|
| Tasks are created in one place, whether they come from the submission or later | New tasks appear a moment after the request, not in its response |
| One job keeps the full history of the file | Creator AF must be able to run many times for one job |
| The recovery of lost messages (ADR-011) covers added destinations too | A cancelled task leaves a message in the queue, which the worker has to read and drop |

### 2. DocBridge API creates the new tasks itself

The API inserts the new tasks and puts them on the Tasks queue during the request.

| Pros | Cons |
|---|---|
| One request adds at most 20 tasks for a file, so it stays fast, and the tasks exist when it ends | A second component creates and queues tasks, so the race with Imp. AF (ADR-009) has to be solved in two places |
| No second pass through the Jobs queue | A second recovery path for messages lost between the database and the queue |

### 3. A new job for the added destinations

Every change creates another job that points to the same staged file.

| Pros | Cons |
|---|---|
| The first job never changes after its submission | The history of one file is split over several jobs, against US-7 |
| Creator AF needs no changes | A staged file belongs to several jobs, so its 30 days and its access depend on all of them |
| | It does not help with removing a destination |

## Decision

**Option 1: change the job, and let the same workers apply the change.**

It keeps one way to create a task and one recovery path, and the job keeps its whole history. Option 2 saves a short wait, but it repeats the hardest logic of the system in another component. Option 3 breaks the history and does not cover removal.

The job record holds the destinations that each file has now. An added destination is written there, a removed one is taken out. Tasks hold the history.

### Adding destinations

1. DocBridge API checks that the user is the submitter, then asks the DMS whether they may use every new destination. If one is refused, nothing is added.
2. In one transaction under the job row lock (ADR-009), the API checks the rules below, adds the destinations to the job with their region and names, and marks the job as active and not queued.
3. After the commit, it sends the job ID to the Jobs queue. If this message is lost, Timer AF sends it again (ADR-011).
4. Creator AF creates a task for every file–destination pair of the record that has none, cancelled tasks aside. If the file is already verified, the task is ready for delivery at once.

The rules:

- **File.** It is verified and still in staging, or it is awaiting upload and its deadline has not passed. The deadline stays 24 hours from the submission.
- **Limit.** A job has at most 20 different destinations. Destinations whose tasks are all cancelled do not count. The count happens under the lock, so two parallel requests cannot exceed it.
- **Again after a removal.** A cancelled destination can be added again. It gets a new task, and the cancelled one stays in the history.
- **Not after a failure.** A destination that failed, was delivered or is still in work cannot be added again for the same file. Re-running failed tasks comes in Release 2.

The database enforces the last two rules as well: a unique index on job, file and destination covers only the tasks that are not cancelled.

### Removing a destination

1. DocBridge API checks that the user is the submitter and locks the job row.
2. If the task exists, the API cancels it with a conditional update: only if it is awaiting upload, or pending with no delivery attempt yet.
3. If Creator AF has not created the task yet, the API stores it as cancelled right away, so the history shows it.
4. The destination is taken out of the job record in the same transaction, so a repeated Jobs message does not create its task again.

- **Exactly one side wins.** Delivery AF takes a task with a conditional update of its own (ADR-009). PostgreSQL lets the second update wait for the first and then checks its condition again, so it changes no rows. Each side must check the number of changed rows. If the API loses, it rejects the request and the delivery goes on.
- **Between retries it is too late.** A task that waits for a retry cannot be cancelled, because an earlier attempt may have reached the DMS.
- **The message stays in the queue.** Delivery AF reads it, sees that the task is cancelled and drops it.

### For both

- **Who.** Only the submitter. Another user who may see the job gets 403, and everyone else gets 404.
- **End of the job.** The job completes when its last task becomes final, and cancelling can be what completes it. An added destination makes a completed job active again, and the 30 days are counted anew from its next completion (ADR-011).
- **Status updates.** DocBridge API publishes the cancellation, and Creator AF publishes the new tasks (ADR-013).

### What it adds to Release 1

- **Status cancelled.** A third final status of a task (ADR-009), set only by DocBridge API. It comes in Release 2 with job cancellation, and this decision uses it. Aggregate job status: cancelled tasks are left out; a job whose tasks are all cancelled is cancelled. They do not count in the delivery failure rate either.
- **Access.** A cancelled destination does not give its team access to the job.
- **Unique task.** The unique index on job, file and destination leaves out cancelled tasks.
- **Lost messages.** Two quick additions must not hide a lost Jobs message from Timer AF (ADR-011), so a job gets a revision number.
- **Upload deadline.** Destinations added later do not extend it, because it belongs to the file.
- **Retention.** Before Timer AF deletes the files of a job, it checks under the job row lock that the job is still completed, and marks its files as removed. So no destination can be added to a file that is about to go.
- **Publisher.** DocBridge API also publishes status changes (ADR-013).

We knowingly accept that new tasks appear shortly after the request, that messages of cancelled tasks pass through the queue for nothing, and that a delivery cannot be stopped once its first attempt has started.

## Ratified by

