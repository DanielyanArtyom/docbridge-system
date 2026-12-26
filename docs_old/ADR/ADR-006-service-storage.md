# ADR-006: Storage for each service

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 07.12.2026 |
| Related | Blueprint PAS-001 §2 Key Terminologies, §3 Definition of Done, §4 JS-3, JS-4, JS-6, §5 High level design, ADR-001, ADR-002, ADR-003 |

## Context

Each service owns its own storage, and other services read its data only through its API: no cross-service joins (ADR-001, Blueprint §5). Two of the storages are ours to choose. The DMS storage belongs to the client's existing platform and is outside this decision. Files themselves live in Blob Storage, not in a database.

- **Auth Service storage** holds users and their credentials (password hashes). It is small, every login reads it, and an email must be unique.
- **DocBridge storage** holds jobs and tasks. It is written by DocBridge API and by the workers: Creator AF, Imp. AF, Delivery AF and Timer AF (ADR-003).

What DocBridge storage has to handle:

- **Volume.** 90,000 deliveries per day means 90,000 task rows per day. Each task moves through up to five statuses (awaiting upload → pending → in-progress → completed / failed), and a single submission creates up to 2,000 tasks at once.
- **Atomic state changes.** Creator AF and Imp. AF race: a task goes on the Tasks queue only when the task exists and its file is verified, whichever happens last (Blueprint §2 Task lifecycle). This needs transactions or conditional updates, so that a task is queued exactly once.
- **Queries.** A user sees the jobs they submitted and the jobs with a destination in their teams, including teammates' jobs (JS-6). Each job shows an aggregate status derived from its tasks (JS-4). Past jobs remain visible with the final status and failure reason of every delivery.

All configuration comes from environment variables or a secrets manager, no secrets appear in source code, and every service must run locally with `docker compose` (§3). The availability target is 99.9%.

## Decision required

Which database does each service use for its own storage?

## Alternatives evaluated

### 1. Azure Database for PostgreSQL (Flexible Server)

A managed PostgreSQL server; Auth Service and DocBridge get one database each.

| Pros | Cons |
|---|---|
| Transactions, unique constraints and conditional updates (`UPDATE … WHERE status = … RETURNING …`) cover the task race and the unique email | The EF Core provider (Npgsql) is maintained by the Npgsql project, not by Microsoft: a step away from the first-party tooling that drove ADR-002 |
| Relational queries fit the data: jobs by destination binder, task counts by status per job | High availability with a standby server raises the SLA but roughly doubles the cost |
| Open-source engine: the data layer is not tied to Azure, which limits the vendor lock-in accepted in ADR-002 to the integration layer | |
| The official PostgreSQL container has native ARM and x86 images: fast local runs in `docker compose` on any developer machine | |
| Microsoft Entra authentication with Managed Identity: services connect without a password (ADR-002) | |
| Cheap burstable tier for low load | |

### 2. Azure SQL Database

A managed SQL Server database; one database per service.

| Pros | Cons |
|---|---|
| Same relational fit for the data as option 1 | The SQL Server container image is x86-only; on Apple Silicon it runs under emulation in Docker Desktop, which is slower |
| First-party Microsoft stack: EF Core's SQL Server provider and the client libraries come from Microsoft | Proprietary engine: moving away from Azure later means moving the data layer as well |
| Microsoft Entra authentication with Managed Identity | Serverless auto-pause adds start-up latency after idle periods; without it, a provisioned database is billed even when load is low |

### 3. Azure Cosmos DB (NoSQL API)

A managed document database; jobs and tasks as documents partitioned by job, users partitioned by email.

| Pros | Cons |
|---|---|
| Serverless pricing and near-unlimited scale | Transactions only within one partition; the "jobs whose destinations I can access" query (JS-6) runs across all partitions |
| Change feed could drive status pushes | Aggregates and filters cost request units that must be modelled and paid for per query |
| Docker emulator for local runs | Access patterns must be designed up front; a new query later can mean re-partitioning the data |
| | EF Core support for Cosmos DB is limited compared with relational providers |

### 4. MongoDB (MongoDB Atlas on Azure)

A managed MongoDB cluster from MongoDB Inc., bought through the Azure Marketplace; jobs, tasks and users as documents in collections.

| Pros | Cons |
|---|---|
| Conditional atomic updates on one document (`findOneAndUpdate` with a status filter) and multi-document transactions on a replica set cover the task race | The data is relational: files and destinations are many-to-many, and a task links a job, a file and a destination. MongoDB has no foreign keys, so these links are kept consistent only by our code |
| Indexes and the aggregation pipeline cover the access query (JS-6) and the task counts per job (JS-4) without per-query request-unit pricing | The managed service comes from a third-party vendor: separate contract, billing and support, outside the Azure services chosen in ADR-002 |
| Official C# driver maintained by MongoDB Inc. | Passwordless access needs workload identity federation set up on the Atlas side; it is not built in as Managed Identity is for Azure databases |
| The official container has native ARM and x86 images, so it runs fast in `docker compose` | The EF Core provider for MongoDB is limited; data access is written against the driver in a different style than EF Core |
| Atlas runs on every major cloud, so the data layer is portable | Its main strengths, flexible schema and sharding, solve problems DocBridge does not have |

## Decision

**Option 1: Azure Database for PostgreSQL (Flexible Server), one database per service.**

The data in both services is relational, and the hardest part, the race between Creator AF and Imp. AF, needs atomic conditional updates. A relational database gives that directly, together with the queries that JS-4 and JS-6 need. Cosmos DB (option 3) would make the access query cross-partition and the race harder to get right, for scale we do not need: 90,000 tasks per day is a modest load for a relational database.

MongoDB (option 4) handles the race and the queries well and is portable, but it gives up what the data needs most: foreign keys and constraints that keep jobs, files, destinations and tasks consistent. Its strengths, flexible schema and sharding, do not apply here, and on Azure it comes from a third-party vendor with its own contract and identity setup.

Between the two relational options, PostgreSQL is chosen over Azure SQL Database (option 2) for three reasons:

- **Portability.** ADR-002 accepts vendor lock-in in the integration layer: queues, functions, storage. PostgreSQL keeps the data layer out of it. The same engine runs on any cloud or on our own servers, so the most valuable part of the system, its data, can move without a database migration.
- **Local development.** Every service must run locally with `docker compose` (§3 Operability). The PostgreSQL image runs natively on both ARM and x86 machines; the SQL Server image runs only under emulation on Apple Silicon.
- **Cost.** The burstable tier keeps the cost low while the load is low.

It stays on the .NET stack: Npgsql is a mature, widely used provider for EF Core and ADO.NET, and Azure supports Microsoft Entra authentication with Managed Identity for PostgreSQL just as for Azure SQL Database.

Specifics of the decision:

- Auth Service and DocBridge each get their own database. The two databases may share one Flexible Server to save cost, but each service connects with its own Managed Identity, mapped to a database role that has rights only on its own database. This keeps the least-privilege split of ADR-001: DocBridge cannot read credentials, and Auth Service cannot read jobs.
- DocBridge API and the DocBridge workers (ADR-003) share the DocBridge database: they are one service in the sense of ADR-001.
- In the cloud, services connect through Microsoft Entra authentication, so no database password exists. Locally, the PostgreSQL container uses a password from an environment variable.
- Code uses only standard PostgreSQL features, without Azure-specific extensions, so that portability holds. `citext` (case-insensitive email in Auth DB) is allowed: it ships with PostgreSQL itself.

We knowingly accept that the database provider is not first-party Microsoft tooling, unlike the rest of the stack, and that a higher SLA through a standby server costs roughly twice as much.

## Ratified by

