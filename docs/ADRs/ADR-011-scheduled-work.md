# ADR-011: Scheduled work: upload deadline, re-queueing, crashed workers and staging retention

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §4 JS-7, §5 High level design, §6 US-4, US-6, US-7, ADR-003, ADR-007, ADR-008, ADR-009, ADR-012, ADR-013, ADR-015 |

## Context

Four pieces of DocBridge work are driven by time, not by a message:

- **Upload deadline.** A task waits in "awaiting upload" until its file arrives (ADR-009). If the file never arrives, for example because the user closed the browser, the task must still end: it fails with the reason "file was not uploaded". The deadline is 24 hours from the submission (US-4).
- **Re-queueing.** Writing to the database and sending a message are not one transaction. A job can be stored without its Jobs message (ADR-007), and a task can be moved to pending without its Tasks message (ADR-009). Both must be found and sent again.
- **Crashed workers.** If Delivery AF crashes, its task stays in-progress with an expired claim (ADR-009). If a worker crashes after the last task of a job became final, the job may never be marked as completed. Both must be found and finished.
- **Staging retention.** Staged files are deleted 30 days after the job completes (§3 Security); until then they can be downloaded (JS-7) and sent to more destinations (US-7).

No delivery may end without a final status (§3 Reliability). Timer AF already exists in Blueprint §5 as a scheduled function on Azure Functions (ADR-003).

## Decision required

How is time-driven work triggered: what runs it, how often, and what exact rules does it apply?

## Alternatives evaluated

### 1. One Timer AF that sweeps the database on a schedule

A timer-triggered function runs every few minutes and handles all these duties with indexed queries.

| Pros | Cons |
|---|---|
| One place for all time-driven work, with no per-job state to keep in a queue | Work happens up to one interval late |
| A missed run is caught up by the next one; nothing depends on a single message arriving | A query runs on every interval even when there is nothing to do |
| The rules (deadline, grace periods, 30 days) live in one piece of code and are easy to change | |

### 2. Service Bus scheduled messages

The API schedules a "deadline" message for each job at submission, and a "delete staging" message 30 days after the job completes.

| Pros | Cons |
|---|---|
| Each action fires at its exact time, with no scanning | Sending the scheduled message is one more write next to the database write: if it is lost, the deadline never fires, so a sweep is needed anyway |
| | Re-queueing lost messages cannot itself rely on messages |
| | A changed rule (a new deadline value) does not apply to messages already scheduled |

### 3. Blob Storage lifecycle policy for retention, Timer AF for the rest

A lifecycle rule deletes staged blobs by age; Timer AF handles the deadline and re-queueing.

| Pros | Cons |
|---|---|
| Retention runs inside Blob Storage, with no code of ours | Lifecycle rules count age from a blob's creation or last change, not from the job's completion, so files of a long-running job, or of a job that became active again (US-7), would be deleted too early |
| | Two mechanisms for scheduled work instead of one |

### 4. Deadline evaluated on read

A task is shown as failed if its deadline has passed when someone reads it; nothing is written.

| Pros | Cons |
|---|---|
| No scheduled work at all for the deadline | No final status is written and no reason is recorded, which breaks "every delivery ends with a final status" |
| | No real-time update reaches the user, because nothing changed |

## Decision

**Option 1: one Timer AF that sweeps the database on a schedule.**

A sweep is the only approach that is also its own safety net: if a run is missed or fails, the next run finds the same work. Scheduled messages (option 2) need a sweep anyway to cover lost messages. A lifecycle policy (option 3) cannot express "30 days after the job completes". Deadlines evaluated on read (option 4) never write a final status.

Specifics of the decision:

- **Schedule.** Timer AF runs every 5 minutes. Azure Functions runs a timer trigger as a single instance at a time, so sweeps normally do not overlap. Each sweep works in batches and is idempotent, so an overlap or a missed run does no harm.
- **Upload deadline.** The deadline is 24 hours from the job's submission. Destinations added later do not extend it, because it belongs to the file. The upload SAS expires shortly after the deadline (ADR-008). Timer AF fails the awaiting tasks of jobs past their deadline, under the job row lock (ADR-009), with the reason "file was not uploaded".
- **Arrival time decides.** A file counts as uploaded in time if its blob was committed before the deadline, whatever time Imp. AF processes it. A slow queue never fails a file that arrived in time: before Timer AF fails a file, it looks for the blob in staging. If the blob arrived before the deadline, Timer AF puts the file into the Upload event queue again instead of failing it. This also covers a lost upload event. A file committed after the deadline is rejected by Imp. AF and its blob deleted.
- **Re-queueing.** Jobs stored but not marked as queued, and pending tasks not marked as sent, older than a grace period of 2 minutes, get their messages sent again. Duplicates are harmless (ADR-007, ADR-009).
- **Crashed workers.** A task in-progress whose claim has expired goes back to pending and gets its message again. If it has already used all 4 attempts, it fails with "retries exhausted" (ADR-014). A job whose tasks are all final but which is not marked as completed is marked now.
- **Staging retention.** A job completes when its last task becomes final. If destinations are added later, the job is active again and the 30 days are counted anew from its next completion (US-7). Under the job row lock, Timer AF checks that the job is still completed and marks its files as removed, so no destination can be added to a file that is about to go. Then it deletes the staged blobs of jobs completed more than 30 days ago. If a run stops in between, the next one deletes the rest. After that, a download returns 404 (ADR-015).
- **Real-time updates.** Every status Timer AF changes is pushed to the client like any other status change (ADR-013).

We knowingly accept that time-driven actions happen up to one interval late, and that an indexed query runs every 5 minutes even when there is nothing to do.

## Ratified by

