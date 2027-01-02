# ADR-011: Scheduled work: upload deadline, re-queueing, crashed workers and staging retention

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §5, §6 US-4, ADR-003, ADR-007, ADR-008, ADR-009, ADR-013

## Context

Some work is started by time, not by a message: files that never arrive, lost messages, crashed workers and old staged files. No delivery may stay without a final status. What runs this work?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. One Timer AF that checks the database** | All rules in one place; the next run catches what the last one missed | Up to one interval late |
| 2. Scheduled Service Bus messages | Exact time | A lost message means lost work, so a regular check is needed anyway |
| 3. Blob lifecycle policy for retention, Timer AF for the rest | No code for retention | Counts from the upload, not from the end of the job |
| 4. Check the deadline when a task is read | No scheduled work | No final status is ever stored |

## Decision

**Option 1.** It is its own safety net: a missed run is caught up by the next one. We accept that actions happen up to 5 minutes late.

- **Schedule.** Every 5 minutes, in batches. Running twice does no harm.
- **Upload deadline.** 24 hours from the submission. Tasks without a file fail with "file was not uploaded".
- **Arrival time decides.** Before failing a file, Timer AF looks for it in staging. If it arrived in time, it goes to the Upload event queue again, which also covers a lost event. Imp. AF rejects and deletes a file that came too late.
- **Lost messages.** Jobs and tasks not marked as sent within 2 minutes get their message again.
- **Crashed workers.** A task with an expired claim goes back to pending, or fails with "retries exhausted" after 4 attempts. A job whose tasks are all final is marked as completed.
- **Retention.** Staged files are deleted 30 days after the job completes, which is when its last task becomes final. The documents stay in the DMS.
- Every changed status is published (ADR-013).
