# ADR-017: Regions and data residency

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 08.12.2026 |
| Related | Blueprint PAS-001 §2 Context, §5 High level design, §6 US-2, ADR-003, ADR-006, ADR-007, ADR-008, ADR-009, ADR-010, ADR-011, ADR-012, ADR-015, ADR-016 |

## Context

The DMS is separated by region, and each task must be delivered to its destination in the correct region (Blueprint §5, US-2). The documents are clinical trial documentation used by hospitals and biotech companies (§2), and such data is often subject to rules about where it may be stored, such as GDPR for EU patients or national health data laws. A DMS split by region usually exists for exactly this reason: so that documents of a region stay in that region.

DocBridge holds a file in staging for up to 30 days after the job completes (ADR-011). If staging lives in one region, a document bound for another region's DMS is stored outside that region for that time, which may break the guarantee the DMS gives.

One submission can send a file to destinations in several regions. Job metadata (file names, checksums, statuses) is stored in the DocBridge database (ADR-006).

The client has not yet stated its residency requirements.

## Decision required

Where are files stored and processed relative to the DMS region they are delivered to?

## Alternatives evaluated

### 1. One region for everything

All of DocBridge, staging included, runs in one Azure region; Delivery AF delivers across regions to each regional DMS.

| Pros | Cons |
|---|---|
| Simplest: one deployment, one storage account, every earlier ADR applies as written | Documents for other regions are stored outside their region for up to 30 days, which may break the client's residency guarantees |
| Lowest cost | Cross-region delivery adds latency to every file |

### 2. Staging per region, everything else central

A staging storage account in each DMS region; the API, the database, the queues and all workers stay in one central region.

| Pros | Cons |
|---|---|
| Files at rest stay in their destination's region | File bytes still pass through central workers on their way to the regional DMS: Imp. AF reads them for the checksum and Delivery AF streams them |
| Small change to the central design | A file sent to several regions is uploaded once per region |

### 3. Regional data plane, central control plane

Each DMS region gets its own staging storage, Imp. AF and Delivery AF. The control plane stays central: Gateway, Auth Service, DocBridge API, the database, the Jobs queue, Creator AF and Timer AF.

| Pros | Cons |
|---|---|
| File bytes never leave their region: browser → regional staging → regional workers → regional DMS | More resources per region: a storage account, a Function app, an Event Grid subscription and a key vault |
| The control plane, which handles only metadata, stays one deployment with one database and one job view | A file sent to several regions is uploaded once per region |
| Adding a region means deploying one more data plane, not a whole system | Regional workers reach the central database across regions, which adds latency to their status updates |

### 4. A full DocBridge stamp per region

A complete, independent DocBridge in each region, from the Gateway to the database.

| Pros | Cons |
|---|---|
| Strongest separation: even metadata stays in the region | A batch spanning regions must be split into separate jobs in separate systems, with no single job view (JS-4) |
| A regional outage affects only that region | Highest cost and operational effort: every component runs once per region |

## Decision

**Option 3: a regional data plane per DMS region, with a central control plane.**

Clinical documents must not be stored, or moved through compute, outside the region the client's DMS keeps them in. Option 3 is the smallest design that guarantees this for file bytes: they go from the browser to a regional staging account, are verified and delivered by workers in the same region, and reach the regional DMS without ever leaving it. Option 1 stores them outside their region, and option 2 still moves them through central workers. A full stamp per region (option 4) also keeps metadata regional, but it loses the single job view and multiplies cost. Only metadata crosses regions in option 3: IDs, statuses, file names and checksums.

**Assumption.** The client requires documents to stay in their DMS region. If it confirms that it does not, option 1 is enough, and the consequences below fall away.

Specifics of the decision:

- **Data plane per region.** Each DMS region has:
  - a staging storage account;
  - an Event Grid subscription feeding a regional Upload event queue;
  - a Function app with Imp. AF and Delivery AF;
  - a regional Tasks queue and Removals queue;
  - a key vault for that region's keys (ADR-018).
- **Control plane in one central region.** Gateway, Auth Service, DocBridge API, the PostgreSQL databases, the Jobs queue, Creator AF, Timer AF, Dead-letter AF and SignalR Service.
- **Messages carry only IDs** (ADR-007), so no document content passes through central queues.
- **Metadata crosses regions.** The central database holds file names, checksums, statuses and failure reasons. Whether file names may leave their region is to be confirmed with the client.

Consequences for earlier ADRs (to be folded in when they are ratified):

- **ADR-008.** A file gets one upload URL per region it is sent to, and the browser uploads one copy per region.
- **ADR-009.** "The file is verified" becomes "the file's copy in the task's region is verified"; Imp. AF works per copy.
- **ADR-010.** Each regional copy is checked against the same submitted SHA-256.
- **ADR-011, ADR-012.** Retention and deletion remove every regional copy.
- **ADR-015.** A download is served from a copy in a region the user's destination belongs to.
- **ADR-007.** Creator AF puts each ready task on the Tasks queue of its destination's region.

We knowingly accept more infrastructure per region, one upload per region for multi-region files, and cross-region database calls from the regional workers.

## Ratified by

