# ADR-014: Retries and dead-letter handling

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Reliability, §4 JS-5, §5 High level design, §6 US-4, ADR-003, ADR-007, ADR-009, ADR-021, ADR-022 |

## Context

Transient failures are retried 3 times (4 attempts in total) before a delivery is marked failed. Every failed delivery is recorded with a reason, no delivery ends without a final status, and the failure rate stays at or below 0.1% (§3 Reliability, JS-5). Blueprint §5 shows a dead-letter queue for each queue (Upload event, Tasks, Jobs).

Failures come in three kinds:

- **Transient.** The DMS Service returns 5xx or 429, or a call times out. A later attempt may succeed.
- **Permanent.** The destination no longer exists, the user lost permission, or the checksum does not match. Another attempt will fail the same way.
- **Crashes.** The worker dies, loses its message lock, or a message makes it fail every time. No code of ours gets the chance to record a status.

Workers are Azure Functions with Service Bus triggers (ADR-003). When a message is not completed, Service Bus delivers it again at once, counts the deliveries, and moves the message to its dead-letter queue after the maximum count. A message in a dead-letter queue does not update any task by itself. Azure Functions offers no configurable retry policy for Service Bus triggers. A delivery attempt can move a file of up to 1 GB, so a retry is costly.

## Decision required

How are failed attempts retried, and how does every failure, including a crash, end in a final status with a reason?

## Alternatives evaluated

### 1. Classified retries with backoff, plus a dead-letter processor

The worker classifies each error. A transient error schedules a retry with a growing delay; a permanent error fails the task at once. A Dead-letter AF turns every dead-lettered message into a final status.

| Pros | Cons |
|---|---|
| Retries are spread over minutes, so a short outage of the DMS does not use up all attempts | Retry logic is our code: classification, attempt counting and scheduling |
| Permanent errors fail at once, with a clear reason and no wasted attempts | One more function: Dead-letter AF |
| Crashes and poison messages also end with a final status, through the dead-letter processor | |
| The attempt count is stored with the task, so the user can see "retry 2 of 3" | |

### 2. Service Bus redelivery only

On any error the worker abandons the message; Service Bus redelivers it until the maximum count, then dead-letters it.

| Pros | Cons |
|---|---|
| No retry code of ours | Redelivery is immediate: a one-minute DMS outage uses up every attempt |
| | Permanent errors are retried for nothing |
| | Dead-lettered messages update no task, so a failure stays silent unless something reads the dead-letter queue |

### 3. Retries inside one execution

The worker retries a failed call itself, waiting between attempts, within one function execution.

| Pros | Cons |
|---|---|
| Simple to write with a resilience library | The execution sits idle and billed while it waits |
| | A crash loses the attempt count, and a restart starts over, re-reading a file of up to 1 GB |
| | Long waits are bounded by the function's execution time |

## Decision

**Option 1: classified retries with backoff, plus a dead-letter processor.**

Backoff spreads retries over time, so they survive short outages that immediate redelivery (option 2) would burn through. Retries outside the execution keep attempts cheap and survive crashes, which retries inside one execution (option 3) cannot. The dead-letter processor is what makes "no delivery ends without a final status" hold even when the worker itself fails.

Specifics of the decision:

- **Count.** One first attempt plus 3 retries, 4 attempts in total, before a task fails with "retries exhausted: <last reason>". This is the rule of Blueprint §3.
- **Classification.**

| Kind | Examples | Action |
|---|---|---|
| Transient | DMS 5xx, 429, timeout, network error | Retry with backoff |
| Permanent | Destination not found, permission denied, checksum mismatch, file changed after verification | Fail at once with the reason |
| Unknown | Any error not classified above | Treated as transient |

- **Backoff.** On a transient error, Delivery AF sets the task back to pending, stores the attempt count and the last error on the task, and schedules a new Tasks message with a delay of 1, 5 and then 15 minutes (values to tune). The original message is completed. A duplicate is harmless (ADR-007).
- **Service Bus as a safety net.** The maximum delivery count on each queue is set above our own retry count, to 10. It only catches crashes, lost locks and poison messages. A message lock is renewed for 5 minutes by default, while one delivery can take almost that long, so the renewal time for Delivery AF is raised well above the longest delivery.
- **Dead-letter AF.** One function reads the dead-letter queues of all queues (Jobs, Upload event, Tasks) and writes a final status:
  - Tasks message → the task fails with "processing error" and the dead-letter reason.
  - Jobs message → every file–destination pair of the job that has no task yet gets one, already failed with the reason. The user sees it like any other failure, and tasks that exist are not touched.
  - Upload event → the file's tasks fail with "file could not be verified".

  It then completes the message and logs it.
- **Alerting.** An alert fires when any dead-letter queue is not empty, so every dead-lettered message is looked at.
- **Other queues.** Creator AF and Imp. AF use the same classification. Their transient errors, mostly database or storage hiccups, are left to Service Bus redelivery, because their work is short and cheap to repeat.
- **Service Bus tier.** Messages carry only IDs (ADR-007), so message size does not drive the tier. The queues stay outside the private network (ADR-022), so Standard is enough.

We knowingly accept our own retry code, one more function, and up to about 21 minutes before a task that keeps failing gets its final status, plus the time of the attempts themselves.

## Rollout note

The delayed retries depend on scheduled messages. The documentation of the local Service Bus emulator does not say whether it supports them, so check this first when the local setup is built.

## Ratified by

