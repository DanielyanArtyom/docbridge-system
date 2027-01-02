# ADR-009: Task lifecycle and the race between Creator AF and Imp. AF

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §2, §6 US-4, ADR-006, ADR-007, ADR-008, ADR-011, ADR-012, ADR-014

## Context

Creator AF creates a task, Imp. AF verifies its file, in any order or at the same moment. A task must be queued exactly once, when both are done, and must never get stuck. How do the two coordinate, and which statuses exist?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Lock the job row** | Correct in any order; plain SQL; one rule for every change of a job | Work on one job waits in line, so transactions must be short |
| 2. Serializable isolation | No explicit locks | One forgotten code path breaks it; many aborts in a burst |
| 3. Service Bus sessions per job | The broker keeps the order | Files of a job are verified one by one; upload events need extra routing |
| 4. Imp. AF waits for the tasks | Only one worker queues tasks | Still needs a lock; valid files can end up in the dead-letter queue |

## Decision

**Option 1.** With the lock, the worker that runs second always sees the result of the first. It is the easiest to understand and test. We accept that every change to a job must follow the lock rule.

**Transitions**

- **new → awaiting upload:** task created (Creator AF)
- **new → failed:** tasks could not be created (Dead-letter AF)
- **awaiting upload → pending:** task exists and its file is verified (Creator AF or Imp. AF, whichever runs second)
- **awaiting upload → failed:** deadline passed (Timer AF); verification failed (Imp. AF or Creator AF, whichever runs second); upload event could not be processed (Dead-letter AF)
- **pending → in-progress:** claimed by a worker (Delivery AF)
- **in-progress → completed:** delivered and verified (Delivery AF)
- **in-progress → pending:** transient failure, retry scheduled (Delivery AF); claim expired, attempts left (Timer AF)
- **in-progress → failed:** claim of the last attempt expired (Timer AF)
- **pending or in-progress → failed:** permanent failure or retries exhausted (Delivery AF, Dead-letter AF); file overwritten after verification (Imp. AF)

Completed and failed are final. Release 2 adds a third final status, cancelled, with job cancellation. Release 3 uses it for removed destinations (ADR-012).

**Rules**

- **Lock.** Creator AF, Imp. AF, Timer AF and Dead-letter AF lock the job row before they change its files or tasks. Delivery AF changes one task with a conditional update and takes no lock.
- **Short transactions.** No network calls under the lock: files are read before it, messages are sent after the commit.
- **Lost message.** A sent task is marked as sent; Timer AF sends the message again for the others (ADR-011). A duplicate is harmless (ADR-007).
- **A claim expires.** The worker extends it while it works. After a crash the next message or Timer AF takes the task over.
- **Job status is calculated, never stored:** *in progress* while tasks are not created or any is not final, then *completed*, *completed with failures* or *failed* (none completed).
