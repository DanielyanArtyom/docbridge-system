# ADR-006: Storage for each service

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §4, §5, ADR-001, ADR-002, ADR-009, ADR-018

## Context

Each service owns its data. Two workers can take the same task at once, so status changes must be atomic. The data is relational: files × destinations, team → binder → folder → document. The target is 90,000 tasks per day. Which database do we use?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Azure Database for PostgreSQL** | Transactions, constraints, conditional updates; runs on any cloud; fast local image on ARM and x86; sign-in without passwords | The EF Core provider is not from Microsoft |
| 2. Azure SQL Database | Same relational fit; first-party | Slow locally on Apple Silicon; ties the data to Microsoft |
| 3. Azure Cosmos DB | Near-unlimited scale | Transactions only inside one partition; the job list reads all partitions |
| 4. MongoDB Atlas | Atomic updates, portable | No foreign keys; a separate vendor and contract |

## Decision

**Option 1: PostgreSQL, one database per service.** The data is relational, and races over a task status need atomic updates. Unlike Azure SQL it is portable and fast on every developer machine.

- **One server, three databases** in Release 1, to save cost. Each service signs in with its own Managed Identity and has rights only to its own database. The DocBridge workers share the DocBridge database.
- **Tiers.** Dev: Burstable. Prod: General Purpose without a standby, which can be added later.
- **Documents** are in the DMS's own storage account, separate from staging. Only the DMS Service has access to it; a browser gets a short-lived link (ADR-015).
- **Portability.** Only standard PostgreSQL features. `citext` is allowed.
- **Passwords.** None in the cloud; locally from an environment variable.

We accept that an outage of the server stops all three services, and that the SLAs add up to about 99.8%, below the target of 99.9%. We measure the real availability in Release 1 and then decide on a standby.
