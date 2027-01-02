# ADR-006: Storage for each service

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §2 Key Terminologies, §3 Definition of Done, §4 JS-1, JS-3, JS-4, JS-6, §5 High level design, §6 US-3, ADR-001, ADR-002, ADR-003, ADR-009, ADR-018 |

## Context

Each service owns its own storage, and other services read its data only through its API: no cross-service joins (ADR-001). There are three storages to choose. Files themselves live in Blob Storage, not in a database.

- **Auth storage** holds users, their credentials (password hashes) and sessions. It is small, every login reads it, and an email must be unique.
- **DMS storage** holds teams, team membership, binders, nested folders and document records. Every access decision depends on it.
- **DocBridge storage** holds jobs, files, tasks and integrity results. It is written by DocBridge API and by the workers: Creator AF, Imp. AF, Delivery AF, Timer AF and Dead-letter AF (ADR-003).

What DocBridge storage has to handle:

- **Volume.** The design target of 90,000 deliveries per day means 90,000 task rows per day. Each task changes status several times (awaiting upload → pending → in-progress → completed / failed), and a single submission creates up to 2,000 tasks at once.
- **Atomic state changes.** Creator AF and Imp. AF race: a task goes on the Tasks queue only when the task exists and its file is verified, whichever happens last (ADR-009). Two workers can also take the same task at the same moment. This needs transactions or conditional updates, so that only one side wins.
- **Queries.** A user sees the jobs they submitted and the jobs with a destination in their teams, including teammates' jobs (JS-6). Each job shows an aggregate status derived from its tasks (JS-4). Past jobs remain visible with the final status and failure reason of every delivery.

What DMS storage has to handle:

- **Hierarchy.** Team → binder → folders nested to any depth → document, with links that must stay consistent.
- **Access checks.** One request asks whether a user may use up to 20 destinations: the user is in the team, the binder belongs to the team and the folder to the binder. The destination browser must load in under 1 second for up to 50 teams (JS-1).

All configuration comes from environment variables or a secrets manager, no secrets appear in source code, and every service must run locally with `docker compose` (§3). The design target for availability is 99.9%.

## Decision required

Which database does each service use for its own storage?

## Alternatives evaluated

### 1. Azure Database for PostgreSQL (Flexible Server)

A managed PostgreSQL server; each of the three services gets its own database.

| Pros | Cons |
|---|---|
| Transactions, unique constraints and conditional updates (`UPDATE … WHERE status = … RETURNING …`) cover the task races and the unique email | The EF Core provider (Npgsql) is maintained by the Npgsql project, not by Microsoft: a step away from the first-party tooling that drove ADR-002 |
| Relational queries fit the data: jobs by destination team, task counts by status per job, nested folders through recursive queries, membership through joins | High availability needs a standby server, billed at the same rate as the main one |
| Open-source engine: the data layer is not tied to Azure, which limits the vendor lock-in accepted in ADR-002 to the integration layer | |
| The official PostgreSQL container has native ARM and x86 images: fast local runs in `docker compose` on any developer machine | |
| Microsoft Entra authentication with Managed Identity: services connect without a password (ADR-002) | |
| Cheap Burstable tier for the dev environment | Burstable is not recommended for production and cannot have a standby, so production starts on the more expensive General Purpose tier |

### 2. Azure SQL Database

A managed SQL Server database; one database per service.

| Pros | Cons |
|---|---|
| Same relational fit for the data as option 1 | The SQL Server container image is x86-only; on Apple Silicon it runs under emulation in Docker Desktop, which is slower |
| First-party Microsoft stack: EF Core's SQL Server provider and the client libraries come from Microsoft | Proprietary engine: moving away from Azure later means moving the data layer as well |
| Microsoft Entra authentication with Managed Identity | Serverless auto-pause adds start-up latency after idle periods; without it, a provisioned database is billed even when load is low |

### 3. Azure Cosmos DB (NoSQL API)

A managed document database; jobs and tasks as documents partitioned by job, users partitioned by email, binders and folders partitioned by team.

| Pros | Cons |
|---|---|
| Serverless pricing and near-unlimited scale | Transactions only within one partition; the "jobs whose destinations I can access" query (JS-6) runs across all partitions |
| Change feed could drive status pushes | Aggregates and filters cost request units that must be modelled and paid for per query |
| Docker emulator for local runs | Access patterns must be designed up front; a new query later can mean re-partitioning the data |
| | EF Core support for Cosmos DB is limited compared with relational providers |

### 4. MongoDB (MongoDB Atlas on Azure)

A managed MongoDB cluster from MongoDB Inc., bought through the Azure Marketplace; jobs, tasks, users, teams and folders as documents in collections.

| Pros | Cons |
|---|---|
| Conditional atomic updates on one document (`findOneAndUpdate` with a status filter) and multi-document transactions on a replica set cover the task race | The data is relational: files and destinations are many-to-many, a task links a job, a file and a destination, and a document sits in a chain of folder, binder and team. MongoDB has no foreign keys, so these links are kept consistent only by our code |
| Indexes and the aggregation pipeline cover the access query (JS-6) and the task counts per job (JS-4) without per-query request-unit pricing | The managed service comes from a third-party vendor: separate contract, billing and support, outside the Azure services chosen in ADR-002 |
| Official C# driver maintained by MongoDB Inc. | Passwordless access needs workload identity federation set up on the Atlas side; it is not built in as Managed Identity is for Azure databases |
| The official container has native ARM and x86 images, so it runs fast in `docker compose` | The EF Core provider for MongoDB is limited; data access is written against the driver in a different style than EF Core |
| Atlas runs on every major cloud, so the data layer is portable | Its main strengths, flexible schema and sharding, solve problems DocBridge does not have |

## Decision

**Option 1: Azure Database for PostgreSQL (Flexible Server), one database per service.**

The data in all three services is relational, and the hardest part, the races over a task status, needs atomic conditional updates. A relational database gives that directly, together with the queries that JS-4 and JS-6 need. Cosmos DB (option 3) would make the access query cross-partition and the races harder to get right, for scale we do not need: 90,000 tasks per day is a modest load for a relational database.

MongoDB (option 4) handles the races and the queries well and is portable, but it gives up what the data needs most: foreign keys and constraints that keep jobs, files and tasks consistent in DocBridge, and teams, binders, folders and documents in the DMS. Its strengths, flexible schema and sharding, do not apply here, and on Azure it comes from a third-party vendor with its own contract and identity setup.

Between the two relational options, PostgreSQL is chosen over Azure SQL Database (option 2) for two reasons:

- **Portability.** ADR-002 accepts vendor lock-in in the integration layer: queues, functions, storage. PostgreSQL keeps the data layer out of it. The same engine runs on any cloud or on our own servers, so the most valuable part of the system, its data, can move without a database migration.
- **Local development.** Every service must run locally with `docker compose` (§3 Operability). The PostgreSQL image runs natively on both ARM and x86 machines, so our databases and the tests that use them are fast everywhere. The SQL Server image runs only under emulation on Apple Silicon. The Service Bus emulator still needs a SQL Server container (ADR-002), but only for itself.

It stays on the .NET stack: Npgsql is a mature, widely used provider for EF Core and ADO.NET, and Azure supports Microsoft Entra authentication with Managed Identity for PostgreSQL just as for Azure SQL Database.

Specifics of the decision:

- Each service gets its own database: Auth DB, DMS DB and DocBridge DB. The three databases share one Flexible Server in Release 1 to save cost, but each service connects with its own Managed Identity, mapped to a database role that has rights only on its own database. This keeps the ownership rule of ADR-001: DocBridge cannot read credentials or team membership, and the DMS cannot read jobs.
- **Tiers.** The dev environment uses the Burstable tier. Production uses General Purpose without a standby in Release 1. Its SLA is 99.9%, and a standby can be enabled later on the same server.
- Document files of the DMS live in their own Blob Storage account, separate from staging. Only the DMS Service has access to it; a browser reads one document with a short-lived link from the DMS Service (ADR-015).
- DocBridge API and the DocBridge workers (ADR-003) share the DocBridge database: they are one service in the sense of ADR-001.
- In the cloud, services connect through Microsoft Entra authentication, so no database password exists. Locally, the PostgreSQL container uses a password from an environment variable.
- Code uses only standard PostgreSQL features, without Azure-specific extensions, so that portability holds. `citext` (case-insensitive email in Auth DB) is allowed: it ships with PostgreSQL itself.

We knowingly accept that the database provider is not first-party Microsoft tooling, unlike the rest of the stack, and that an outage of the shared server stops all three services.

We also accept that the SLAs of the components do not add up to the design target of 99.9%. A Gateway on Container Apps (99.95%, see ADR-005), the services on Container Apps (99.95%) and one PostgreSQL server (99.9%) give about 99.8% together, and about 99.9% with a standby in a second zone (99.99%). An SLA is a financial commitment, not a forecast, so we measure the real availability in Release 1 and decide on the standby from that.

## Ratified by

