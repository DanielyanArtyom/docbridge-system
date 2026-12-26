# ADR-012: Deleting a file everywhere

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 07.12.2026 |
| Related | Blueprint PAS-001 §5 High level design, §6 US-5, §7 item 3, ADR-001, ADR-005, ADR-007, ADR-009, ADR-014 |

## Context

The user who submitted a job can delete any of its files at any time, whether the file is still in staging or already delivered (Blueprint §7 item 3, US-5). DocBridge then removes the file everywhere: from staging and from the destinations it was delivered to. Unfinished tasks of the file fail with the reason "file deleted"; completed tasks keep their status.

A deletion arrives through one of two routes:

- **Staged file.** The user deletes it in DocBridge, through a DocBridge API route.
- **Delivered document.** The user deletes the document in the DMS, and the DMS Service sends a delete request to DocBridge API.

A file can be in several states when the deletion arrives: not yet uploaded, verified and queued, being delivered right now, or already delivered to some destinations. Removing delivered copies means calls to the DMS API in each destination's region, and any of those calls can fail. Every API endpoint must reject unauthenticated requests (§3 Security), and the DMS Service is not a user with a JWT.

## Decision required

How does a deletion request become "file removed everywhere", reliably, and who may trigger it?

## Alternatives evaluated

### 1. Mark the file deleted, then remove copies asynchronously through a queue

DocBridge API records the deletion and fails unfinished tasks in one transaction, then queues one removal message per copy (the staged blob and each delivered document). A worker removes the copies with retries.

| Pros | Cons |
|---|---|
| The API responds at once; removal of up to 20 delivered copies across regions does not hold the request | Removal is eventual: copies disappear shortly after the request, not at the moment it returns |
| Each copy is removed and retried on its own, with the same retry and dead-letter rules as deliveries (ADR-014) | One more queue and one more kind of message |
| The deletion is recorded before anything is removed, so a task in flight can see it and stop | |

### 2. Delete everything synchronously in the API request

DocBridge API deletes the staged blob and calls the DMS API for each delivered copy before it responds.

| Pros | Cons |
|---|---|
| Simple: one request, one place | Up to 20 DMS calls across regions inside one HTTP request: slow, and at risk of gateway timeouts |
| The response tells the user the final result | A partial failure leaves some copies in place with no retry |

### 3. Remove only the staged file

DocBridge deletes the staged blob and fails unfinished tasks; delivered copies stay in the DMS.

| Pros | Cons |
|---|---|
| Simplest; no DocBridge calls to the DMS delete API | Contradicts the requirement to remove the file everywhere (§7 item 3) |

## Decision

**Option 1: mark the file deleted, then remove every copy asynchronously through a Removals queue.**

Recording the deletion first and removing copies through a queue is the only option that both answers the user at once and removes every copy reliably, with retries per copy. Synchronous deletion (option 2) cannot retry a failed copy; removing only the staged file (option 3) does not meet the requirement.

Specifics of the decision:

- **Staged-file route.** Only the job's submitter may delete its files: the user ID in the JWT must match the job's submitter. Anyone else gets 404, so the file's existence is not revealed.
- **DMS route.** The DMS Service calls a separate DocBridge API route with a service token, not a user JWT. Auth Service issues the token to the DMS Service through the OAuth client-credentials flow, with a scope that allows only this route. The request names the delivered document and the user who deleted it; the user ID is the same in both services (ADR-016).
  - If that user is the job's submitter, DocBridge removes the file everywhere.
  - If not, DocBridge records only that this one copy was removed in the DMS. The DMS owns its documents, so the copy is gone either way.
- **Mark first.** Under the job row lock (ADR-009), the file is marked deleted, its awaiting and pending tasks fail with the reason "file deleted", and one removal message is stored per copy: the staged blob and each completed delivery. Completed tasks keep their status (US-5); their copies are marked as removed once removal succeeds.
- **Tasks in flight.** Delivery AF checks the file's state before it marks a task completed. If the file was deleted meanwhile, it removes the document it just delivered and marks the task failed with "file deleted".
- **Removal worker.** Removal messages go to a Removals queue handled by Delivery AF, which already has the DMS client, the region routing, the throughput cap (ADR-007) and the retry rules (ADR-014).
- **Permission to remove a copy.** Delivery AF calls the DMS with the `documents:delete` scope, which covers only documents delivered by DocBridge. The submitter's membership is not checked: they may have left the team since.
- **DMS document ID.** To remove a delivered copy, Delivery AF stores the DMS document ID returned on delivery with each completed task.
- **Late uploads.** A SAS may still be valid after its file was deleted. Imp. AF deletes any blob that arrives for a deleted file.
- **Response.** Both routes answer `202 Accepted`. The removal state of each copy is visible on the job.

We knowingly accept that removal is eventual, that a new queue is added, and that DocBridge depends on the DMS delete API.

## Ratified by

