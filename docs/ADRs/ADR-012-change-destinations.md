# ADR-012: Changing destinations after submission

**Status:** Proposed; planned for Release 3, not built in Release 1 · **Date:** 02.01.2027 · **Related:** Blueprint §4 JS-9, §6 US-7, ADR-001, ADR-007, ADR-009, ADR-011, ADR-013

## Context

The submitter can send a file to more destinations or remove one whose delivery has not started, without a new upload. The job is already being processed by several workers, and a message cannot be taken out of a queue. How do we change destinations so that no delivery is lost, doubled, or both cancelled and delivered?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Change the job, the same workers apply it** | One way to create a task; one recovery path; full history in one job | New tasks appear a moment later; messages of cancelled tasks are read for nothing |
| 2. The API creates the new tasks itself | Tasks exist at once | The race with Imp. AF has to be solved in a second place |
| 3. A new job for added destinations | The first job never changes | History of a file is split over jobs; does not cover removal |

## Decision

**Option 1.** It repeats no logic and keeps the history of a file in one job. We accept that a delivery cannot be stopped once its first attempt has started.

**Adding**

- The API asks the DMS about every new destination. If one is refused, nothing is added.
- Under the job row lock it adds them to the job and marks the job as active and not queued, then sends the job ID to the Jobs queue again. Creator AF creates the missing tasks. Timer AF covers a lost message (ADR-011).
- The file must be verified and in staging, or awaiting upload before its deadline. The deadline is not extended.
- At most 20 destinations per job. Destinations whose tasks are all cancelled do not count.
- A cancelled destination can be added again and gets a new task. A failed, delivered or active one cannot.

**Removing**

- The API cancels the task with a conditional update: only if it is awaiting upload, or pending with no attempt yet. Between retries it is too late, because an earlier attempt may have reached the DMS.
- If the task does not exist yet, it is stored as cancelled right away. The destination is taken out of the job in the same transaction.
- If Delivery AF takes the task first, the request is rejected and the delivery goes on.
- Delivery AF drops the message of a cancelled task.

**Both**

- Only the submitter may do it. Others who see the job get `403`, everyone else `404`.
- An added destination makes a completed job active again, and the 30 days are counted anew. Cancelling the last open task completes the job.

**What it adds to Release 1**

- **Status cancelled**, final, set only by DocBridge API. It comes in Release 2 with job cancellation, and this decision uses it. Cancelled tasks are left out of the job status and the failure rate; a job whose tasks are all cancelled is cancelled.
- A cancelled destination gives its team no access to the job.
- The unique index on job, file and destination leaves out cancelled tasks.
- A job gets a revision number, so two quick changes do not hide a lost message from Timer AF.
- Before deleting staged files, Timer AF checks under the lock that the job is still completed, and marks the files as removed.
- DocBridge API also publishes status changes (ADR-013).
