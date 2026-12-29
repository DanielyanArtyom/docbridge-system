# ADR-007: From submission to deliveries

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §4 JS-3, JS-4, JS-5, §5 High level design, §6 US-4, US-7, ADR-002, ADR-003, ADR-006, ADR-009, ADR-012, ADR-014 |

## Context

A submission maps up to 100 files to up to 20 destinations: up to 2,000 file–destination pairs, each one a task (Blueprint §2). Each file is up to 1 GB, and it is delivered into the DMS through its API.

The requirements that shape how a submission becomes deliveries:

- **Fast acknowledgement.** The API confirms a submission in under 500 ms at p99, regardless of batch size, and the new job appears in the user's list right away (JS-3).
- **Independence.** Every task has its own status, and one failed delivery never blocks or cancels the others (JS-4).
- **Retries and no silent loss.** Transient failures are retried 3 times; every delivery ends as completed or failed with a reason, unless the submitter cancels it (JS-5, US-7, §3 Reliability).
- **Volume.** The design target is 90,000 deliveries per day, arriving in bursts of up to 2,000 tasks per submission.
- **Files arrive after the submission.** The client uploads files only after the API has accepted the job (ADR-008), so a task can exist before its file does. It is queued for delivery only when both the task and its verified file exist (ADR-009).
- **Destinations change later.** The submitter can add destinations to a job after the submission (US-7).

The workers run on Azure Functions (ADR-003) and keep their state in the DocBridge database (ADR-006). Queues are Azure Service Bus (ADR-002), which delivers each message at least once: after a crash or a lock timeout, the same message can arrive again.

## Decision required

How does an accepted submission turn into individual deliveries: what is queued, at what granularity, and which component creates the tasks?

## Alternatives evaluated

### 1. Two-stage queue: one message per job, then one message per task

DocBridge API stores the job and puts one message on the Jobs queue. Creator AF reads it, creates the job's tasks, and puts each ready task on the Tasks queue. Delivery AF takes one task message and delivers one file to one destination.

| Pros | Cons |
|---|---|
| The API does the same small amount of work for any batch size: one job with its files and destinations and one message, so the 500 ms acknowledgement holds for 2,000 pairs | Two queues and two workers between a submission and its first delivery: more moving parts and a little more latency |
| One message per task: each delivery is retried, dead-lettered and scaled on its own, and a failure touches only its own task | Writing to the database and sending a message cannot be one transaction, so a crash between them needs a recovery path |
| Delivery AF instances scale with the length of the Tasks queue, so a 2,000-task burst is spread across many instances | At-least-once delivery means every worker must handle the same message twice without harm |
| Fits the "awaiting upload" lifecycle: tasks can exist before their files and be queued later by Imp. AF (ADR-009) | |

### 2. API creates all tasks and queues them during the request

DocBridge API writes the job and all its tasks, and sends one message per ready task before it responds.

| Pros | Cons |
|---|---|
| One stage fewer: no Jobs queue and no Creator AF | The API's work grows with the batch: up to 2,000 task rows and messages per request put the 500 ms p99 at risk |
| Tasks are visible as soon as the API responds | A crash in the middle of a request leaves part of a batch written and part not |
| | The API takes on worker work, so a burst of submissions loads the same instances that serve the users |

### 3. One message per job, a worker delivers the whole job

DocBridge API puts the job on a queue; one worker execution delivers all of its pairs, in sequence or in parallel inside that execution.

| Pros | Cons |
|---|---|
| Simplest flow: one queue, one worker | One execution carries up to 2,000 deliveries of files up to 1 GB: it runs for a very long time and cannot spread across instances |
| | A crash or timeout affects the whole job; a retry repeats or has to skip deliveries already done |
| | Retries and failure reasons per task have to be built inside the worker instead of coming from the queue |

### 4. Durable Functions orchestration per job

A Durable Functions orchestrator per job fans out one activity per task, waits for upload events, and collects the results.

| Pros | Cons |
|---|---|
| Fan-out, waiting for events, retries and fan-in come built into the framework | Orchestration state lives in the framework's own store next to the DocBridge database: two sources of truth for task status |
| The orchestrator knows when all tasks of a job are done | An orchestration with 2,000 activities and 100 external events builds a large history that is replayed on every step |
| | Orchestrator code must follow replay rules (deterministic code only), and the model ties the workflow deeper to Azure Functions than ADR-003 accepted |

## Decision

**Option 1: a two-stage queue, one message per job on the Jobs queue, then one message per task on the Tasks queue.**

This is the only option where the API's work stays the same for any batch size and every delivery is a separate unit of work. The Jobs queue keeps the API fast (JS-3): it records the job and hands the expansion into tasks to Creator AF. The Tasks queue makes each delivery independent (JS-4): a task message is retried, dead-lettered and scaled on its own, so a failing destination or a broken file affects only its own tasks. Option 2 puts the 500 ms acknowledgement at risk for large batches, option 3 makes a whole job one long and fragile execution, and option 4 adds a second store of task state next to the DocBridge database.

Specifics of the decision:

- **Messages carry IDs, not data.** The Jobs message holds only the job ID, and a Tasks message holds only the task ID. The submission itself (files, checksums, mapping to destinations) is stored with the job in the DocBridge database. This keeps messages far below Service Bus size limits for any batch.
- **The API does not write the pairs as rows.** It stores the job, its files (up to 100) and its destinations (up to 20) in one transaction. The mapping of files to destinations is one field of the job, so 2,000 pairs do not become 2,000 inserts while the user waits. Creator AF expands the mapping into task rows. Destinations added later take the same path: the API adds them to the job and sends its ID to the Jobs queue again, and Creator AF creates only the missing tasks (ADR-012).
- **Recovery for a lost Jobs message.** The API stores the job first, then sends the message, then marks the job as queued. If the API crashes in between, the job stays unqueued. Timer AF (ADR-003) finds jobs that have stayed unqueued past a short grace period and sends their messages again. No submission is left without tasks.
- **Repeated submission.** The client sends a unique key with each submission. If the same user sends the same key again, for example after a double click or a lost connection, the API returns the existing job instead of creating a second one.
- **Every worker is idempotent.** Among the tasks that are not cancelled, a task is unique per job, file and destination, enforced by a unique index in the database (ADR-006), so a repeated Jobs message creates no duplicate tasks. Delivery AF claims a task with a conditional update from "pending" to "in-progress" and skips a task that is already completed, failed or cancelled.
- **Delivery throughput is capped.** The maximum number of instances and the number of deliveries per instance are set so that the DMS Service is not overloaded by a burst of 2,000 tasks. On Flex Consumption the maximum number of instances is one setting for a whole Function app, and the other workers do not need this limit, so Delivery AF gets a Function app of its own; the other workers share a second one.
- **Out of scope here.** How a task becomes ready once its file is verified (the Creator AF / Imp. AF race) is decided in ADR-009. Retry counts and dead-letter handling are decided in ADR-014.

We knowingly accept two stages between a submission and its first delivery, the recovery path for the gap between the database write and the message send, and the duty to make every worker idempotent.

## Ratified by

