# ADR-007: From submission to deliveries

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §4, §6 US-4, ADR-003, ADR-006, ADR-008, ADR-009, ADR-014

## Context

A submission has up to 2,000 file–destination pairs, but must be confirmed in under 500 ms. Every delivery must succeed or fail on its own. Service Bus can deliver a message twice. How does a submission turn into deliveries?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Two queues: a message per job, then a message per task** | Same small work for the API at any batch size; each delivery retries and scales alone | Two queues and two workers; messages can be lost between the database and the queue |
| 2. The API creates and queues all tasks | No Jobs queue, no Creator AF | Up to 2,000 rows and messages per request put the 500 ms at risk |
| 3. One message per job, one worker delivers everything | Simplest flow | One very long run; a crash affects the whole job |
| 4. Durable Functions | Fan-out and retries built in | A second store of task status; heavy history for 2,000 tasks |

## Decision

**Option 1.** Only it keeps the API fast for any batch and every delivery independent. We accept two stages, a recovery path for lost messages, and that every worker must handle a repeated message.

- **Messages carry only IDs.** The data is in the DocBridge database.
- **The API does not write the pairs as rows.** It stores the job, files and destinations in one transaction, with the mapping as one field. Creator AF creates only the tasks that are missing.
- **Lost message.** The API stores the job, sends the message, then marks the job as queued. Timer AF sends the message again for jobs that stayed unqueued (ADR-011).
- **Repeated submission.** The client sends a unique key; the same key from the same user returns the existing job.
- **Repeated message.** A task is unique per job, file and destination. Delivery AF claims a task with a conditional update and skips finished ones.
- **Throughput is capped** to protect the DMS Service. The cap is set per Function app, so Delivery AF has an app of its own and the other workers share a second one.
