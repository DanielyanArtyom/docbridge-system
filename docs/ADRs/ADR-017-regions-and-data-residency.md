# ADR-017: Regions and data residency

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §2 Context, §5 High level design, §8 Releases, ADR-001, ADR-006, ADR-007, ADR-008, ADR-010, ADR-011, ADR-015, ADR-018, ADR-020 |

## Context

Hospitals of one organization can be in different regions, such as the US and the EU (Blueprint §2). Their documents are clinical trial documentation, and such data is often subject to rules about where it may be stored, such as GDPR for EU patients or national health data laws.

A document is stored in two places: in the DMS for good, and in staging until 30 days after the job completes (ADR-011). Its bytes also pass through Imp. AF, Delivery AF and the DMS Service. If any of these is in another region, the document leaves its own region for that time.

One submission can send a file to destinations in several regions. Names of files, teams and users, checksums and statuses are in the databases (ADR-006).

Release 1 runs a single deployment with one organization. Routing by region is a theme of Release 2 (Blueprint §8). The client has not yet stated its requirements about where data may be stored.

## Decision required

In how many regions does Release 1 run, and what does it prepare for more than one?

## Alternatives evaluated

### 1. One region for everything, with the region stored on every destination

All three services, staging, the queues and the workers run in one Azure region. The DMS stores a region for every team, and DocBridge stores it for every destination, although only one value exists.

| Pros | Cons |
|---|---|
| Simplest: one deployment, and every other ADR applies as written | Documents of all teams are stored in one region, so Release 1 cannot serve teams whose documents must stay in different regions |
| Lowest cost | An outage of the region stops the whole system |
| The data is ready for routing by region, so Release 2 needs no migration for it | The stored region has no effect yet, so nothing proves that it is right |

### 2. Regional data plane, central control plane

Each region gets its own staging, Imp. AF, Delivery AF and storage of documents. The Gateway, Auth Service, DocBridge API, its database, Creator AF and Timer AF stay central.

| Pros | Cons |
|---|---|
| File bytes never leave their region: browser → staging → workers → DMS, all in one region | More resources per region: storage accounts, Function apps, queues and keys |
| The central part handles only metadata and keeps one list of jobs | A file sent to several regions is uploaded once per region |
| A new region means one more data plane, not a whole system | Names and statuses still leave their region |

### 3. A complete copy of the system per region

Every region runs all three services with their own databases.

| Pros | Cons |
|---|---|
| Strongest separation: even metadata stays in the region | A batch for several regions has to be split into jobs in separate systems, with no single view of it (JS-4) |
| An outage of one region affects only that region | Highest cost: every component runs once per region |

### 4. Staging per region, everything else central

Each region has its own staging; all services and workers run in one region.

| Pros | Cons |
|---|---|
| Staged files rest in the region of their destination | The bytes still pass through the central workers and the central DMS, so the document leaves its region anyway |
| A small change to the central design | A file sent to several regions is uploaded once per region |

## Decision

**Option 1: Release 1 runs in one region, and every destination carries its region.**

Release 1 has one organization and has to prove that the pipeline works. Several regions would multiply the infrastructure before that is known. Keeping the region in the data costs almost nothing now and saves a migration later.

**Option 2 is the direction for Release 2.** It is the smallest design in which the bytes of a document never leave their region. Option 4 does not achieve that, and option 3 loses the single view of a job. It is a direction, not a decision: Release 2 gets its own ADR.

**Condition.** Release 1 may be used only for teams whose documents may all be stored in the chosen region. The client has to confirm this before real documents are loaded.

Specifics of the decision:

- **The region of a team is set automatically.** The DMS takes it from its deployment settings when a team is created. It is not part of the initial data (ADR-020).
- **DocBridge stores the region with each destination** when it is added to a job (ADR-001). In Release 1 it is only stored and has no effect on processing.
- **The region is a parameter of the deployment** (ADR-020), not a constant in code. The region has to offer every Azure service we use.

What Release 2 would change if it follows option 2:

- a file gets one upload link and one verified copy per region it is sent to (ADR-008, ADR-010);
- tasks go to the queue of their region (ADR-007);
- retention covers every copy (ADR-011), and a download comes from the document storage in the region of the team (ADR-015);
- each region has its own encryption keys (ADR-018).

What stays open until Release 2: where the list of teams and their members is stored when there are two regions, and whether names of files, teams and users may leave their region.

We knowingly accept that Release 1 cannot keep documents of different teams in different regions, and that an outage of the region stops the system.

## Ratified by

