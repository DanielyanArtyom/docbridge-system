# ADR-014: Retries and dead-letter handling

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §4 JS-5, ADR-003, ADR-007, ADR-009, ADR-021, ADR-022

## Context

A delivery gets 3 retries, and every failure must end with a status and a reason, even when a worker crashes. Service Bus repeats a message at once and then moves it to a dead-letter queue, which updates no task. How do we retry and record failures?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Our own retries with growing delays, plus Dead-letter AF** | Survives a short outage of the DMS; permanent errors fail at once; crashes get a status too | Our own retry code and one more function |
| 2. Service Bus redelivery only | No code | A one-minute outage uses up all attempts; dead-lettered failures stay silent |
| 3. Retries inside one run | Simple | Pays for waiting; a crash loses the count |

## Decision

**Option 1.** Delays survive short outages, and Dead-letter AF catches what the workers cannot record themselves. We accept that a failing task gets its final status after about 21 minutes plus the attempts themselves.

- **Count.** 4 attempts in total, then "retries exhausted: <last reason>".
- **Permanent, fail at once:** destination not found, permission denied, checksum mismatch, file changed after verification.
- **Transient, retry:** 5xx, 429, timeout, network error and everything unknown.
- **Delays.** 1, 5 and 15 minutes. Delivery AF stores the attempt and the error, sets the task to pending and schedules a new message.
- **Service Bus** moves a message to the dead-letter queue after 10 deliveries. This catches only crashes and broken messages. The lock of Delivery AF is renewed for longer than the longest delivery.
- **Creator AF and Imp. AF** leave transient errors to Service Bus redelivery: their work is cheap to repeat.
- **Dead-letter AF** writes the final status, then completes and logs the message:
  - Tasks message → the task fails with "processing error" and the reason
  - Jobs message → every pair without a task gets one, already failed; existing tasks are not touched
  - Upload event → the tasks of the file fail with "file could not be verified"
- **Alert** when any dead-letter queue is not empty.
- **Tier.** Service Bus Standard: messages carry only IDs, and the queues are not in the private network (ADR-022).

**Check first:** the documentation of the local Service Bus emulator does not say whether it supports scheduled messages.
