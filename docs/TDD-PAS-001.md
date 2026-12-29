# PAS-001 - DocBridge Technical Design

| Field | Value |
|---|---|
| Document Type | Technical Design Document (TDD) |
| Status | Draft |
| Blueprint | [PAS-001 - DocBridge Blueprint](./blueprint-pas-1.md) |
| Decisions | [ADR-001 to ADR-022](./blueprint-pas-1.md#7-decisions-with-architectural-impact) |
| Collaborators | Artyom Danielyan |
| Last Updated | 29.12.2026 |

### Change Log

| Version | Changes | Date | Author |
|---|---|---|---|
| 1 | Differences from the Blueprint (§1), tech stack and solution layout (§2) | 29.12.2026 | Artyom |
| 2 | Data model (§3) | 29.12.2026 | Artyom |
| 3 | API contracts (§4), steps of Release 1 (§5), Release 2, failures, testing, launch and open questions (§6 to §8) | 29.12.2026 | Artyom |
| 4 | Review: short tech stack, folders per service, client structure (§2); tables instead of arrays, fewer indexes, no audit tables, shorter statuses (§3); one scheme of paths, a shorter Gateway (§4) | 29.12.2026 | Artyom |

---

## How to read this document

The Blueprint says what we build and why, the ADRs record the decisions, and this document says how we build it. If they disagree, the Blueprint and the ADRs are right, and this document has to be fixed.

Every step refers to a user story (US), a job story (JS) or an ADR. A detail that is in neither the Blueprint nor an ADR is marked **(new)**, with the reason next to it.

---

## 1. Differences from the Blueprint

| # | Blueprint says | We do | Why |
|---|---|---|---|
| S1 | The diagram in §5.1 shows API Management | The Gateway is our own service, as in §5.2 ([ADR-005](./ADRs/ADR-005-api-gateway.md)) | Only the label on the diagram is out of date |

---

## 2. Tech stack and solution layout

### 2.1 Tech stack

The reasons are in the ADRs ([Blueprint §7](./blueprint-pas-1.md#7-decisions-with-architectural-impact)). Choices that no ADR records are marked **(new)**.

- **Services:** .NET 10, ASP.NET Core with controllers **(new)**, on Azure Container Apps
- **Gateway:** YARP
- **Workers:** Azure Functions, Flex Consumption, isolated worker model
- **Data:** PostgreSQL 16, EF Core with Npgsql **(new)**
- **Files:** Azure Blob Storage, separate accounts for staging and documents
- **Messages:** Azure Service Bus Standard, Event Grid
- **Statuses:** Azure SignalR Service, serverless
- **Secrets and keys:** Azure Key Vault
- **Client (new):** React, TypeScript, Vite, MUI, Redux Toolkit, axios, Formik with Yup, on Azure Static Web Apps
- **Client, files and statuses (new):** `hash-wasm` (the hash built into browsers cannot process a 1 GB file in parts), `@azure/storage-blob`, `@microsoft/signalr`
- **Infrastructure and CI/CD:** Bicep, GitHub Actions
- **Monitoring (new):** Application Insights through OpenTelemetry
- **Tests (new):** xUnit, Testcontainers, Vitest

### 2.2 Solution layout

Each service has a folder of its own, with its code, its database migrations and its tests.

```
src/
  auth/
    Auth.Api/                   Sign-in, sessions, tokens, public keys, user administration
    Auth.Tests/
  dms/
    Dms.Api/                    Teams, binders, folders, membership, documents
    Dms.Tests/
  docbridge/
    DocBridge.Api/              Jobs, files, destination changes, SignalR connection
    DocBridge.Delivery/         Function app 1: Delivery AF
    DocBridge.Functions/        Function app 2: Creator AF, Imp. AF, Timer AF, Dead-letter AF
    DocBridge.Core/             Rules without I/O: task transitions, limits, failure classification
    DocBridge.Data/             EF Core model, migrations, SQL for locks and claims
    DocBridge.DmsClient/        HTTP client for the DMS
    DocBridge.Tests/
  gateway/
    Gateway/                    Routes, JWT and administrator role check, rate limits, CORS
    Gateway.Tests/
  shared/
    JwtValidation/              The check of a JWT, used by the Gateway and the three services
  client/                       The SPA, see below
infra/                          Azure resources described as code (Bicep)
  main.bicep
  modules/                      network, storage and keys, databases, queues, HTTP services,
                                workers, SPA, Gateway, monitoring
tools/
  blob-event-relay/             Local only: imitates the upload event of Event Grid (ADR-008)
  smoke-test/                   Sends a batch through the API and waits for the result
.github/workflows/              ci.yml, deploy.yml
DocBridge.sln                   All .NET projects
docker-compose.yml
.env.example                    Names of all local settings, without real values
```

- **Services do not reference each other.** Code in `auth/`, `dms/` and `docbridge/` meets only through HTTP, so the boundaries of [ADR-001](./ADRs/ADR-001-service-boundaries.md) are visible in the folders.
- **`Auth.Api` and `Dms.Api` are one project each**, with folders `Controllers`, `Domain`, `Data` and `Migrations`. DocBridge has several projects because its API and two Function apps use the same rules and the same database.
- **`JwtValidation` is the only shared code.** The Gateway and all three services check the signature, expiry, issuer and audience of a token ([ADR-005](./ADRs/ADR-005-api-gateway.md)). It is one small project, so this check is written and tested once and not copied four times. Nothing else goes there.
- **`infra` creates the cloud, not the application.** It describes every Azure resource (network, databases, queues, storage, access rights). The pipeline applies it to dev and prod, so the two are built in the same way and nothing is clicked together by hand ([ADR-020](./ADRs/ADR-020-infrastructure-as-code-and-ci-cd.md)). It is not used locally.
- **Triggers and controllers stay thin.** The logic of DocBridge lives in `DocBridge.Core` and `DocBridge.Data`, so moving a worker to a container means rewriting only its trigger ([ADR-003](./ADRs/ADR-003-worker-compute.md)).
- **Migrations and initial data.** Each of the three databases has its own migration bundle. `Auth.Api` and `Dms.Api` also have a `seed` command, each for its own database. DocBridge has no initial data.

**Client (new).** One React application for users and administrators:

```
src/client/src/
  common/
    constants/                  routes.ts, api.ts, actionTypes.ts
    types.ts
  components/
    layout/                     AppLayout
    ui/                         Components used by several features
  features/
    auth/                       Sign-in, password change, RequireAuth
    destinations/               Tree of teams, binders and folders (US-3, US-7)
    batch/                      Files, checksums, mapping, upload (US-4)
    jobs/                       Lists, page of a job, download, change of destinations (US-5 to US-7)
    admin/                      Users, teams, binders, folders (US-2), RequireAdmin
  lib/                          axiosClient, signalrClient, hash.worker, toast
  store/                        Redux Toolkit slices, store.ts
  App.tsx, main.tsx, router.tsx, theme.ts
```

- A feature keeps its own logic in its `lib/` folder. Tests stand next to the file they test.
- All paths of the API are in `common/constants/api.ts`, all paths of pages in `routes.ts`.
- The access token lives only in memory, not in `localStorage`. After a `401`, `axiosClient` renews it once with the session cookie and repeats the request (§4.2).

### 2.3 Environments

| | Local | Dev | Prod |
|---|---|---|---|
| Runs on | `docker compose` | Azure | Azure |
| SPA | `http://localhost:5173` | `https://app.dev.docbridge.<tld>` | `https://app.docbridge.<tld>` |
| Gateway | `http://localhost:8080` | `https://api.dev.docbridge.<tld>` | `https://api.docbridge.<tld>` |
| Databases | PostgreSQL in a container | Burstable tier | General Purpose tier, no standby ([ADR-006](./ADRs/ADR-006-service-storage.md)) |
| Files, queues, statuses | Azurite, Service Bus emulator, SignalR emulator | Azure services | Azure services |
| Upload event | `blob-event-relay` | Event Grid | Event Grid |
| Access between components | Connection strings of the emulators, service credentials from `.env` | Managed Identity, service credentials from Key Vault | Same as dev |
| JWT signing key | A key file created on the first start, outside git **(new)**: Key Vault has no local version here | Key Vault | Key Vault |
| Initial data | Two super administrators, teams, binders, folders, the client `delivery-af` | Same as local | The two super administrators and `delivery-af` |
| First passwords | `.env` | Key Vault | Key Vault |

- **Own domain (new).** The SPA and the Gateway must share one domain. The session cookie is `SameSite=Strict`, so the browser sends it only within one site, and the default Azure addresses of the two are different sites: the session could not be renewed there. The name `docbridge.<tld>` is a placeholder until a domain is bought. Local work does not need one.
- **Super administrators in the initial data.** Auth Service and the DMS Service use the same two fixed user IDs. Locally and in dev the DMS also adds both users to the starting teams, so the whole flow can be tried right after the first start. In prod they have no team, as the Blueprint allows for an administrator.
- **Same code everywhere.** Environments differ only in configuration, which comes from environment variables or Key Vault (Blueprint §3).

---

## 3. Data model

Three databases, one per service. A table lives only in the database of the service that owns the data ([ADR-001](./ADRs/ADR-001-service-boundaries.md)). For data of another service only the ID is stored, without a foreign key.

Rules for all tables:

- Only standard PostgreSQL 16 features are used ([ADR-006](./ADRs/ADR-006-service-storage.md)).
- Every `id` of type `uuid` is created by the service, not by the database.
- Times are `timestamptz` in UTC.
- Migrations must work with both the old and the new version of the code ([ADR-020](./ADRs/ADR-020-infrastructure-as-code-and-ci-cd.md)).
- The checks in the tables are **(new)**: a bug in the code then gives an error instead of wrong data.

### 3.1 Auth DB

**Owns:** users, the administrator role, passwords, sessions, credentials of our own components.
**Keeps IDs of:** nothing. Auth DB does not know the teams of a user.

```sql
CREATE EXTENSION IF NOT EXISTS citext;      -- emails are compared without regard to case

CREATE TABLE users (
    id              uuid PRIMARY KEY,       -- the same user ID in all services, "sub" in the JWT
    email           citext NOT NULL UNIQUE,
    name            text NOT NULL,
    password_hash   text NOT NULL,          -- PasswordHasher of ASP.NET Core Identity
    is_admin        boolean NOT NULL DEFAULT false,
    is_super_admin  boolean NOT NULL DEFAULT false,   -- set only by the initial data (ADR-016)
    is_disabled     boolean NOT NULL DEFAULT false,
    activated_at    timestamptz,            -- null until the DMS has stored the teams (ADR-016)
    failed_sign_ins int NOT NULL DEFAULT 0, -- in a row, since the last successful sign-in
    locked_until    timestamptz,            -- sign-in is refused until then
    created_at      timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT ck_users_super_admin CHECK (is_admin OR NOT is_super_admin)
);

CREATE TABLE refresh_tokens (
    id              uuid PRIMARY KEY,
    user_id         uuid NOT NULL REFERENCES users (id),
    session_id      uuid NOT NULL,          -- one per sign-in, kept when the token is renewed
    token_hash      bytea NOT NULL UNIQUE,  -- SHA-256; the token itself is never stored
    expires_at      timestamptz NOT NULL,   -- 7 days
    rotated_at      timestamptz,            -- replaced by a newer token of the same session
    revoked_at      timestamptz             -- session ended
);
CREATE INDEX ix_refresh_tokens_user ON refresh_tokens (user_id);

CREATE TABLE service_clients (              -- components that get a service token (ADR-016)
    client_id       text PRIMARY KEY,       -- Release 1 has one: 'delivery-af'
    secret_hash     text NOT NULL
);

CREATE TABLE service_client_scopes (
    client_id       text NOT NULL REFERENCES service_clients (client_id),
    scope           text NOT NULL,          -- 'documents:ingest'
    PRIMARY KEY (client_id, scope)
);
```

| Rule | How it is kept |
|---|---|
| Who can sign in | `activated_at` is set (the DMS has stored the teams), `is_disabled` is false, `locked_until` is empty or in the past |
| At least one active super administrator always remains | In one transaction: lock the rows of all super administrators (`FOR UPDATE`, in the order of `id`), check that the one who acts is an active super administrator and not the target, then change the target |
| A stolen refresh token is noticed | Using a token with `rotated_at` set ends the whole session: all tokens with the same `user_id` and `session_id` |
| Changing a password ends the other sessions | Revoke all tokens of the user except those of the current `session_id`. A password set by an administrator, or disabling the user, revokes all of them. Found by `ix_refresh_tokens_user` |
| Password guessing is stopped **(new)** | The 10th wrong password in a row sets `locked_until` to 15 minutes from now and the counter to 0. Attempts during the lock are not counted. A successful sign-in or a password set by an administrator clears both columns |
| The table of tokens does not grow forever **(new)** | A sign-in deletes the expired tokens of that user |
| A component gets only its own scopes | The service token carries the rows of `service_client_scopes` for that `client_id` |

There is no table for the history of accounts **(new)**: no story or ADR asks for it. Sign-ins and changes of accounts are written to the log.

Auth Service needs the scope `memberships:write` for the DMS, but it has no row in `service_clients`: it holds the signing key and issues this token to itself. The row of `delivery-af` is created by the `seed` command in every environment, including prod. Running `seed` again after the secret has changed in Key Vault updates the hash.

### 3.2 DMS DB

**Owns:** teams, membership, binders, folders, documents.
**Keeps IDs of:** users → Auth Service, tasks → DocBridge Service.

```sql
CREATE TABLE teams (                        -- a team is a hospital
    id                  uuid PRIMARY KEY,
    name                text NOT NULL,
    region              text NOT NULL,      -- from the deployment settings, not from the administrator (ADR-017)
    docbridge_enabled   boolean NOT NULL DEFAULT false
);
CREATE UNIQUE INDEX ux_teams_name ON teams (lower(name));

CREATE TABLE team_members (                 -- the whole access model of Release 1 (ADR-016)
    team_id             uuid NOT NULL REFERENCES teams (id),
    user_id             uuid NOT NULL,      -- user ID of Auth Service
    added_at            timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, user_id)
);
CREATE INDEX ix_team_members_user ON team_members (user_id);

CREATE TABLE binders (
    id                  uuid PRIMARY KEY,
    team_id             uuid NOT NULL REFERENCES teams (id),
    name                text NOT NULL
);
CREATE UNIQUE INDEX ux_binders_name ON binders (team_id, lower(name));

CREATE TABLE folders (
    id                  uuid PRIMARY KEY,
    binder_id           uuid NOT NULL REFERENCES binders (id),
    parent_folder_id    uuid,               -- null = directly in the binder
    name                text NOT NULL,
    CONSTRAINT ux_folders_binder UNIQUE (binder_id, id),
    CONSTRAINT fk_folders_parent FOREIGN KEY (binder_id, parent_folder_id) REFERENCES folders (binder_id, id)
);
CREATE UNIQUE INDEX ux_folders_name ON folders (binder_id, parent_folder_id, lower(name)) NULLS NOT DISTINCT;

CREATE TABLE documents (
    id                  uuid PRIMARY KEY,   -- also the name of the blob
    binder_id           uuid NOT NULL REFERENCES binders (id),
    folder_id           uuid,               -- null = directly in the binder
    file_name           text NOT NULL,      -- may repeat inside a folder
    content_type        text NOT NULL,
    size_bytes          bigint NOT NULL,
    sha256              bytea NOT NULL,     -- calculated by the DMS from the received bytes (ADR-021)
    uploaded_by         uuid NOT NULL,      -- the submitter, never a technical account (ADR-016)
    task_id             uuid NOT NULL UNIQUE,   -- a repeated delivery finds the existing document (ADR-021)
    created_at          timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT fk_documents_folder FOREIGN KEY (binder_id, folder_id) REFERENCES folders (binder_id, id),
    CONSTRAINT ck_documents_sha256 CHECK (octet_length(sha256) = 32)
);
```

| Rule | How it is kept |
|---|---|
| Names of teams, binders and folders do not repeat within their parent **(new)**: otherwise it is easy to pick the wrong destination | The three unique indexes on names. "Site 1" and "site 1" count as the same name |
| A folder and its parent, and a document and its folder, are in the same binder | Foreign keys on `(binder_id, …)` |
| A user is never removed from their last team | In one transaction: lock all rows of the user in `team_members` (`FOR UPDATE`, in the order of `team_id`), delete only if more than one was found |
| One task gives one document | `UNIQUE (task_id)`. Every request writes to a blob with a new document ID, so two attempts of one task never mix their bytes. The one that inserts its row second deletes its blob and returns the existing document |
| A user sees only their teams (US-3) | `team_members`: its primary key answers "is this user in this team", `ix_team_members_user` gives all teams of a user |
| A team is in the right region | `region` is written from the settings when the team is created and never changed |

There is no table for the organization **(new)**: Release 1 has exactly one, and nothing reads it.

### 3.3 DocBridge DB

**Owns:** jobs, staged files, tasks, results of integrity checks.
**Keeps IDs of:** users → Auth Service; teams, binders, folders, documents → DMS Service. The names stored next to them are a copy made when a destination is added, for the history of the job only ([ADR-001](./ADRs/ADR-001-service-boundaries.md)).

```sql
CREATE TYPE task_status AS ENUM ('awaiting_upload', 'pending', 'in_progress', 'completed', 'failed', 'cancelled');

CREATE TABLE jobs (
    id                      uuid PRIMARY KEY,
    submitter_user_id       uuid NOT NULL,
    submitter_name          text NOT NULL,      -- from the JWT, as it was at submission
    idempotency_key         uuid NOT NULL,      -- sent by the client with every submission (ADR-007)
    mapping                 jsonb NOT NULL,     -- which file goes to which destinations now, see below
    task_count              int NOT NULL,       -- current file-destination pairs, known before the tasks exist
    submitted_at            timestamptz NOT NULL DEFAULT now(),
    upload_deadline         timestamptz NOT NULL,   -- submitted_at + 24 hours
    revision                int NOT NULL DEFAULT 1, -- + 1 every time destinations are added
    revised_at              timestamptz NOT NULL DEFAULT now(),
    queued_at               timestamptz,        -- Jobs message of this revision sent
    tasks_created_at        timestamptz,        -- tasks of this revision created
    completed_at            timestamptz,        -- the last task became final
    staging_closed_at       timestamptz,        -- retention started: files can no longer be used
    staging_deleted_at      timestamptz,        -- all blobs of the job are deleted
    CONSTRAINT ux_jobs_idempotency UNIQUE (submitter_user_id, idempotency_key)
);
CREATE INDEX ix_jobs_submitter ON jobs (submitter_user_id, submitted_at DESC);
CREATE INDEX ix_jobs_timer ON jobs (completed_at) WHERE staging_deleted_at IS NULL;

CREATE TABLE job_destinations (                 -- every destination the job has or had, 20 current ones at most
    job_id              uuid NOT NULL REFERENCES jobs (id),
    destination_id      uuid NOT NULL,          -- the folder, or the binder if there is no folder
    team_id             uuid NOT NULL,
    team_name           text NOT NULL,          -- names as they were when the destination was added
    binder_id           uuid NOT NULL,
    binder_name         text NOT NULL,
    folder_id           uuid,
    folder_path         text,                   -- 'Contracts / 2026'
    region              text NOT NULL,          -- stored only, no effect in Release 1 (ADR-017)
    removed_at          timestamptz,            -- set when no file of the job goes there any more (US-7)
    PRIMARY KEY (job_id, destination_id),
    CONSTRAINT ck_job_destinations_id CHECK (destination_id = coalesce(folder_id, binder_id))
);
CREATE INDEX ix_job_destinations_team ON job_destinations (team_id) WHERE removed_at IS NULL;

CREATE TABLE files (                            -- the blob is always '{job_id}/{id}'
    id                  uuid PRIMARY KEY,       -- created by the API at submission
    job_id              uuid NOT NULL REFERENCES jobs (id),
    file_name           text NOT NULL,          -- the user's name, never used as a path (ADR-008)
    content_type        text NOT NULL,
    size_bytes          bigint NOT NULL,
    sha256              bytea NOT NULL,         -- calculated by the browser (ADR-010)
    blob_etag           text,                   -- the verified version of the blob (ADR-010)
    blob_committed_at   timestamptz,            -- arrival time, compared with the deadline (ADR-011)
    verified_at         timestamptz,
    rejected_at         timestamptz,            -- not verified, or overwritten after verification
    rejection_code      text,
    rejection_reason    text,
    CONSTRAINT ck_files_sha256 CHECK (octet_length(sha256) = 32),
    CONSTRAINT ck_files_result CHECK (verified_at IS NULL OR rejected_at IS NULL),
    CONSTRAINT ck_files_verified CHECK (verified_at IS NULL OR (blob_etag IS NOT NULL AND blob_committed_at IS NOT NULL)),
    CONSTRAINT ck_files_rejected CHECK (rejected_at IS NULL OR (rejection_code IS NOT NULL AND rejection_reason IS NOT NULL))
);
CREATE INDEX ix_files_job ON files (job_id);

CREATE TABLE tasks (
    id                  uuid PRIMARY KEY,
    job_id              uuid NOT NULL REFERENCES jobs (id),
    file_id             uuid NOT NULL REFERENCES files (id),
    destination_id      uuid NOT NULL,

    status              task_status NOT NULL,
    attempts            int NOT NULL DEFAULT 0, -- 4 at most (ADR-014)
    next_attempt_at     timestamptz,            -- when a pending task is due
    sent_at             timestamptz,            -- Tasks message for this attempt sent
    claimed_until       timestamptz,            -- until when the worker holds the task (ADR-009)
    last_error          text,                   -- technical detail, for us only

    failure_code        text,                   -- see §3.4
    failure_reason      text,                   -- shown to the user (JS-5)

    dms_document_id     uuid,
    submitted_sha256    bytea NOT NULL,         -- the three integrity fields are the proof of JS-8 (ADR-010)
    delivered_sha256    bytea,
    integrity_ok        boolean,

    created_at          timestamptz NOT NULL DEFAULT now(),
    finished_at         timestamptz,

    CONSTRAINT fk_tasks_destination FOREIGN KEY (job_id, destination_id) REFERENCES job_destinations (job_id, destination_id),
    CONSTRAINT ck_tasks_attempts CHECK (attempts BETWEEN 0 AND 4),
    CONSTRAINT ck_tasks_pending CHECK (status <> 'pending' OR next_attempt_at IS NOT NULL),
    CONSTRAINT ck_tasks_claim CHECK ((status = 'in_progress') = (claimed_until IS NOT NULL)),
    CONSTRAINT ck_tasks_final CHECK ((status IN ('completed', 'failed', 'cancelled')) = (finished_at IS NOT NULL)),
    CONSTRAINT ck_tasks_failed CHECK (status <> 'failed' OR (failure_code IS NOT NULL AND failure_reason IS NOT NULL)),
    CONSTRAINT ck_tasks_completed CHECK (status <> 'completed' OR (dms_document_id IS NOT NULL AND integrity_ok IS TRUE))
);
CREATE UNIQUE INDEX ux_tasks_pair ON tasks (job_id, file_id, destination_id) WHERE status <> 'cancelled';
CREATE INDEX ix_tasks_job ON tasks (job_id, file_id);
CREATE INDEX ix_tasks_unsent ON tasks (next_attempt_at) WHERE status = 'pending' AND sent_at IS NULL;
CREATE INDEX ix_tasks_claimed ON tasks (claimed_until) WHERE status = 'in_progress';
```

`jobs.mapping` holds what has to be delivered now. An added destination is written here, a removed one is taken out; the history is in `tasks` ([ADR-012](./ADRs/ADR-012-change-destinations.md)):

```json
{ "<file ID>": ["<destination ID>", "<destination ID>"] }
```

**Why the mapping is not a table.** It can have 2,000 pairs, and `tasks` is already the table of these pairs. The API writes only the job, up to 100 files and up to 20 destinations in one transaction, and Creator AF turns the mapping into tasks later ([ADR-007](./ADRs/ADR-007-asynchronous-delivery.md)). Nothing searches inside the mapping: it is always read together with its job.

| Rule or query | How it is kept |
|---|---|
| Changes of one job do not mix ([ADR-009](./ADRs/ADR-009-task-lifecycle.md)) | Every transaction that changes the mapping, destinations, files or tasks of a job first locks its row in `jobs` (`FOR UPDATE`). The only exception is Delivery AF, which changes one task at a time |
| One active task per file and destination | `ux_tasks_pair`. A cancelled destination can be added again and gets a new task |
| No task without a known destination, no failure without a reason, no completed task without a document and a matching checksum | `fk_tasks_destination`, `ck_tasks_failed`, `ck_tasks_completed` |
| At most 20 destinations per job | The API counts the rows of `job_destinations` with `removed_at` empty, under the lock |
| A repeated submission returns the same job | `ux_jobs_idempotency` |
| A lost Jobs message is found | `ix_jobs_timer`: active jobs with `queued_at` empty, 2 minutes after `revised_at`. After sending, the API sets `queued_at` only if `revision` is still the one it sent **(new)**: otherwise two quick changes could hide a lost message |
| A lost Tasks message is found | `ix_tasks_unsent`, 2 minutes after `next_attempt_at`. A retry clears `sent_at` and sets `next_attempt_at` **(new)** |
| Crashed workers are found | `ix_tasks_claimed` for expired claims, `ix_jobs_timer` for jobs left open |
| Files past the upload deadline are found | `ix_jobs_timer`: active jobs past `upload_deadline` |
| Staged files are deleted 30 days after completion | `ix_jobs_timer`: jobs with an old `completed_at`. Timer AF first sets `staging_closed_at` under the lock, then deletes the blobs, then sets `staging_deleted_at` |
| List of jobs (US-5) | `ix_jobs_submitter` for own jobs, `ix_job_destinations_team` for jobs of the teams. The two are combined with `UNION`: with `OR` PostgreSQL reads the whole table |
| Files and tasks of a job, tasks of a file | `ix_files_job`, `ix_tasks_job` |
| Who may download a file (US-6) | A task of the file that is not cancelled, whose destination is in a team of the user |

"Active" means that `completed_at` is empty. `ix_jobs_timer` holds only jobs whose files are still in staging, so it does not grow with the history.

**Changing destinations.** An addition writes the mapping, adds rows to `job_destinations` or clears their `removed_at`, increases `revision`, sets `revised_at`, clears `queued_at`, `tasks_created_at` and `completed_at`, and recalculates `task_count`. A removal writes the mapping and `task_count`, and sets `removed_at` if no other file goes to that destination.

### 3.4 Statuses

**Task:**

- **Awaiting upload:** the task exists, its file is not verified yet
- **Pending:** ready for delivery, waits for a worker or for the next attempt
- **In progress:** a worker holds it until `claimed_until`
- **Completed:** the document is in the DMS and the checksum matches
- **Failed:** has a reason
- **Cancelled:** the submitter removed the destination

The last three are final. Which transitions are allowed and who makes them is in [ADR-009](./ADRs/ADR-009-task-lifecycle.md). Together with the status are written:

- **to pending:** `next_attempt_at` (now, or in 1, 5 or 15 minutes for a retry); `sent_at` is cleared until the message is sent
- **to in progress:** `attempts` + 1 and `claimed_until`, which is cleared when the task leaves this status
- **to completed:** `dms_document_id`, `delivered_sha256`, `integrity_ok`, `finished_at`
- **to failed:** `failure_code`, `failure_reason`, `finished_at`
- **to cancelled:** `finished_at`

Delivery AF claims a task with one statement. If it returns no row, the message is dropped:

```sql
UPDATE tasks
SET status = 'in_progress', attempts = attempts + 1, claimed_until = now() + @claim
WHERE id = @taskId
  AND attempts < 4
  AND (status = 'pending' OR (status = 'in_progress' AND claimed_until < now()))
RETURNING *;
```

**(new)** The worker remembers the `attempts` value it got. It extends the claim and writes the result only `WHERE id = @taskId AND status = 'in_progress' AND attempts = @attempts`. A worker that lost its claim therefore cannot overwrite the result of the one that took over.

**Failure codes (new).** The user sees the reason. The code is for the failure rate (Blueprint §8), which counts only failures of the system for verified files.

Counted:

- `destination_not_found`: destination not found
- `checksum_mismatch`: the delivered file does not match the submitted one
- `retries_exhausted`: retries exhausted: …
- `processing_error`: processing error: …

Not counted:

- `not_uploaded`: file was not uploaded
- `verification_failed`: file failed verification: …
- `verification_error`: file could not be verified
- `file_changed`: file changed after verification
- `permission_denied`: permission denied

**File.** Its state follows from the columns: *waiting* (neither `verified_at` nor `rejected_at`), *verified*, *rejected*. A verified file that was overwritten becomes rejected. Rejected is final. When the upload deadline passes, Timer AF rejects a waiting file as `not_uploaded` together with its tasks. Only a file whose tasks were all cancelled before the upload can stay waiting, and nothing depends on it any more.

**User.** *Not activated* (`activated_at` is null) → *active* ↔ *disabled*.

**Job.** The status is calculated when it is read and never stored ([ADR-009](./ADRs/ADR-009-task-lifecycle.md)):

```sql
SELECT CASE
         WHEN j.tasks_created_at IS NULL
           OR count(*) FILTER (WHERE t.status IN ('awaiting_upload', 'pending', 'in_progress')) > 0 THEN 'in_progress'
         WHEN count(*) FILTER (WHERE t.status IN ('completed', 'failed')) = 0 THEN 'cancelled'
         WHEN count(*) FILTER (WHERE t.status = 'failed') = 0                 THEN 'completed'
         WHEN count(*) FILTER (WHERE t.status = 'completed') = 0              THEN 'failed'
         ELSE 'completed_with_failures'
       END AS job_status
FROM jobs j
LEFT JOIN tasks t ON t.job_id = j.id
WHERE j.id = @jobId
GROUP BY j.id;
```

`completed_at` is set by whoever makes the last task final, in a short transaction of its own after that change is committed. The two statements must stay separate: the second one has to see everything that was committed while the first one waited for the lock.

```sql
SELECT 1 FROM jobs WHERE id = @jobId FOR UPDATE;

UPDATE jobs SET completed_at = now()
WHERE id = @jobId
  AND completed_at IS NULL
  AND tasks_created_at IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM tasks
                  WHERE job_id = @jobId AND status IN ('awaiting_upload', 'pending', 'in_progress'));
```

If the worker crashes before this transaction, Timer AF completes the job ([ADR-011](./ADRs/ADR-011-scheduled-work.md)).

---

## 4. API contracts

A route belongs to the service that owns the data behind it, and every caller below is allowed by the table of calls in [ADR-001](./ADRs/ADR-001-service-boundaries.md).

### 4.1 Conventions

- **Paths.** Every path starts with the service: `/auth/v1`, `/dms/v1`, `/docbridge/v1`. The next part shows who the route is for:
  - `/admin/`: the admin section of the SPA. Only an administrator gets through the Gateway.
  - `/internal/`: calls between our own components inside the network. The Gateway never forwards them, so they cannot be reached from the internet.
  - everything else: the SPA with the JWT of the user.
- **Access column.** *Open*: no token. *User*: a user JWT. *Admin*: a user JWT with the administrator role, which the Gateway checks ([ADR-005](./ADRs/ADR-005-api-gateway.md)). *Scope*: a service token with that scope. No route accepts both a user token and a service token.
- **Errors.** `application/problem+json` (RFC 9457) with an extra field `code`, for example `last_team`, so the client does not have to read texts. Validation errors list every wrong item.
- **`401`** no valid token. **`403`** the user may know that the thing exists, but may not do this. **`404`** it does not exist, or the user may not know that it does. **`409`** the current state does not allow it.
- **Lists.** `?page=&limit=`, answer `{ items, total }`. The default limit is 50, the highest is 100, unless stated otherwise.
- **Names** of teams, binders, folders and users are trimmed, 1 to 200 characters.

**User token.** Claims: `sub` (user ID), `name`, `role` (`user` or `admin`), `iss`, `aud` (all three services), `exp` (15 minutes). **Service token.** Claims: `sub` (client ID), `scope`, `iss`, `aud` (the DMS only), `exp` (60 minutes). Both are signed with RS256 ([ADR-016](./ADRs/ADR-016-users-and-access.md)).

### 4.2 Auth Service

**For the client** (US-1)

| Method and path | Access | Request | Response | Errors |
|---|---|---|---|---|
| `POST /auth/v1/login` | Open | `{ email, password }` | `200 { accessToken, expiresIn }` and the session cookie | `401` wrong password, disabled or not activated user, locked sign-in: always the same answer |
| `POST /auth/v1/refresh` | Session cookie | – | `200 { accessToken, expiresIn }` and a new cookie | `401` |
| `POST /auth/v1/logout` | User and session cookie | – | `204`, the session is ended | |
| `PUT /auth/v1/me/password` | User and session cookie | `{ currentPassword, newPassword }` | `204`, the other sessions are ended | `400 wrong_password`, `weak_password` |

**For the administrator** (US-2)

| Method and path | Request | Response | Errors |
|---|---|---|---|
| `GET /auth/v1/admin/users?search=&ids=` | – | `200 { items: [{ id, email, name, isAdmin, isSuperAdmin, isDisabled, isActivated, createdAt }], total }` | |
| `POST /auth/v1/admin/users` | `{ email, name, password, isAdmin, teamIds[] }` | `201 { id }` | `400 team_required`, `weak_password`; `409 email_taken`; `503 dms_unavailable` |
| `PATCH /auth/v1/admin/users/{userId}` | `{ name?, isDisabled?, isAdmin? }` | `204` | `403 super_admin_only`; `404`; `409 super_admin_role` |
| `PUT /auth/v1/admin/users/{userId}/password` | `{ password }` | `204`, all sessions of the user are ended | `400 weak_password`; `403 super_admin_only`; `404` |

**For our own components.** The browser never calls these.

| Method and path | Caller | What it is for |
|---|---|---|
| `POST /auth/v1/internal/token` | Delivery AF | Sign-in of a component instead of a person. Delivery AF works when the user is offline, so it sends its own ID and secret and gets a service token for the DMS ([ADR-016](./ADRs/ADR-016-users-and-access.md)). `200 { accessToken, expiresIn }`, or `401` |
| `GET /auth/.well-known/jwks.json` | Gateway, DMS Service, DocBridge API | The public keys that check the signature of a JWT. Only Auth Service has the private key and can sign; with the public one others can check, but not sign ([ADR-005](./ADRs/ADR-005-api-gateway.md)) |
| `GET /auth/.well-known/openid-configuration` | Same | `200 { issuer, jwks_uri }`: the name of the issuer and the address of the keys. The standard JWT check of ASP.NET Core reads this address first and then loads and renews the keys by itself |

The two `.well-known` paths are a standard, so they keep their form. They are open, because public keys are not a secret.

- **Session cookie.** `HttpOnly; Secure; SameSite=Strict; Path=/auth/v1`, so it reaches refresh, sign-out and the password change and nothing else. The client keeps the access token only in memory. Routes that read the cookie also require the header `X-Requested-With`, which another site cannot send without the consent of our CORS rules.
- **Two tabs (new).** Two tabs may refresh at the same moment with the same cookie. A token that was replaced less than 10 seconds ago is therefore still accepted and gives a new token of the same session. Later use counts as theft and ends the session.
- **Creating a user.** Auth Service stores the user as not activated, calls `PUT /dms/v1/internal/users/{userId}/teams`, then activates them. If the DMS fails, the answer is `503`. Sending the request again with the same email continues with the same user and takes over the new name, password and teams; `409` is only for an activated user. An administrator may have no teams, and then the DMS is not called.
- **Passwords (new).** At least 12 characters. The first one is set by the administrator. A wrong `currentPassword` counts as a failed sign-in (§3.1).
- **Super administrators.** Disabling one or setting a password for one needs another super administrator, otherwise `403 super_admin_only`. Taking away their role is always `409 super_admin_role`.
- **Email** cannot be changed in Release 1.

### 4.3 DMS Service

**For the client and DocBridge API**, on behalf of the user. The DMS checks the membership of the user in the token on every request.

| Method and path | Caller | Access | Request | Response | Errors | Story |
|---|---|---|---|---|---|---|
| `GET /dms/v1/teams?docbridgeEnabled=` | Client; DocBridge API | User | – | `200 [{ id, name, region }]`: the teams of the user | | US-3, US-5, US-6 |
| `GET /dms/v1/teams/{teamId}/binders` | Client | User | – | `200 [{ id, name }]` | `403` | US-3 |
| `GET /dms/v1/binders/{binderId}/folders` | Client | User | – | `200 [{ id, name }]`: top level | `403` | US-3 |
| `GET /dms/v1/folders/{folderId}/folders` | Client | User | – | `200 [{ id, name }]`: one level | `403` | US-3 |
| `POST /dms/v1/internal/destinations/check` | DocBridge API | User | `{ destinations: [{ teamId, binderId, folderId? }] }`, 20 at most | `200 [{ allowed, region, teamName, binderName, folderPath }]` in the same order; only `allowed: false` for a refused one | `400` | US-4, US-7 |

- A binder or folder that does not exist gives the same `403` as one of another team, so nobody can find out what other teams have.
- A destination is allowed when the user is a member of the team, DocBridge is turned on for it, the binder belongs to the team and the folder to the binder.
- The tree has teams, binders and folders only. Release 1 has no route that lists or opens documents (Blueprint §2, Out of scope).

**For our own components**, with a service token.

| Method and path | Caller | Access | Request | Response | Errors | Story |
|---|---|---|---|---|---|---|
| `POST /dms/v1/internal/documents` | Delivery AF | Scope `documents:ingest` | Multipart: first `{ taskId, binderId, folderId?, fileName, contentType, sizeBytes, sha256, onBehalfOf }`, then the bytes | `201 { documentId, sha256 }`; `200` with the same body if the task was already delivered | `403 not_a_member`; `404 destination_not_found`; `422 checksum_mismatch` | US-4 |
| `PUT /dms/v1/internal/users/{userId}/teams` | Auth Service | Scope `memberships:write` | `{ teamIds[] }` | `204`: the new user is in exactly these teams, all or none | `422 unknown_team` | US-2 |

The order of checks in `POST /dms/v1/internal/documents`: the task was already delivered → return the document; the submitter is not a member → `403`; the destination does not exist → `404`; only then the bytes are read ([ADR-021](./ADRs/ADR-021-file-transfer-to-dms.md)). The DocBridge flag is not checked here: deliveries accepted before it was turned off are finished ([ADR-016](./ADRs/ADR-016-users-and-access.md)).

**For the administrator** (US-2). The DMS owns teams, binders, folders and membership, so only the DMS can create and rename them. The admin section of the SPA calls these routes, as it calls Auth Service for users. They are apart from the routes of the user, because an administrator manages all teams without being a member of them.

| Method and path | Request | Response | Errors |
|---|---|---|---|
| `GET /dms/v1/admin/teams` | – | `200 { items: [{ id, name, region, docbridgeEnabled, memberCount }], total }` | |
| `POST /dms/v1/admin/teams` | `{ name, docbridgeEnabled }` | `201 { id, region }` | `409 name_taken` |
| `PATCH /dms/v1/admin/teams/{teamId}` | `{ name?, docbridgeEnabled? }` | `204` | `404`, `409 name_taken` |
| `GET /dms/v1/admin/teams/{teamId}/members` | – | `200 { items: [{ userId, addedAt }], total }` | `404` |
| `PUT /dms/v1/admin/teams/{teamId}/members/{userId}` | – | `204`, also if already a member | `404` |
| `DELETE /dms/v1/admin/teams/{teamId}/members/{userId}` | – | `204` | `404`, `409 last_team` |
| `GET /dms/v1/admin/users/{userId}/teams` | – | `200 [{ id, name }]` | |
| `GET /dms/v1/admin/teams/{teamId}/binders` | – | `200 [{ id, name }]` | `404` |
| `POST /dms/v1/admin/teams/{teamId}/binders` | `{ name }` | `201 { id }` | `404`, `409 name_taken` |
| `PATCH /dms/v1/admin/binders/{binderId}` | `{ name }` | `204` | `404`, `409 name_taken` |
| `GET /dms/v1/admin/binders/{binderId}/folders?parentId=` | – | `200 [{ id, name }]`: one level | `404` |
| `POST /dms/v1/admin/binders/{binderId}/folders` | `{ name, parentFolderId? }` | `201 { id }` | `404`, `409 name_taken` |
| `PATCH /dms/v1/admin/folders/{folderId}` | `{ name }` | `204` | `404`, `409 name_taken` |

The DMS knows users only by ID. The members screen reads their names from `GET /auth/v1/admin/users?ids=`.

### 4.4 DocBridge API

All routes are called by the client with a *User* token.

| Method and path | Request | Response | Errors | Story |
|---|---|---|---|---|
| `POST /docbridge/v1/jobs` | Header `Idempotency-Key` (UUID); body below | `201 { jobId, taskCount, uploads: [{ fileId, uploadUrl, expiresAt }] }`; `200` with the existing job for a repeated key | `400`; `403 destination_not_allowed`; `503 dms_unavailable` | US-4 |
| `GET /docbridge/v1/jobs?scope=active\|past` | Limit 20, at most 50 | `200 { items: [{ jobId, submitterName, submittedAt, completedAt, fileCount, taskCount, counts, status }], total }` | | US-5 |
| `GET /docbridge/v1/jobs/{jobId}` | – | `200 { jobId, submitterName, isSubmitter, submittedAt, uploadDeadline, completedAt, stagingUntil, taskCount, counts, status }` | `404` | US-5 |
| `GET /docbridge/v1/jobs/{jobId}/files` | – | `200 [{ fileId, name, sizeBytes, contentType, sha256, state, rejectionReason, canDownload }]`, 100 at most | `404` | US-5, US-6, US-7 |
| `GET /docbridge/v1/jobs/{jobId}/tasks?status=&fileId=` | Limit 100 | `200 { items: [{ taskId, fileId, fileName, destination: { destinationId, teamName, binderName, folderPath }, status, attempts, failureReason, integrity: { submittedSha256, deliveredSha256, ok }, createdAt, finishedAt }], total }` | `404` | US-5 |
| `POST /docbridge/v1/files/{fileId}/upload-url` | – | `200 { uploadUrl, expiresAt }` | `403 not_submitter`; `404`; `409 not_awaiting_upload` | US-4 |
| `POST /docbridge/v1/files/{fileId}/download-url` | – | `200 { url, expiresIn: 120 }` | `404` for every refusal | US-6 |
| `POST /docbridge/v1/files/{fileId}/destinations` | `{ destinations: [{ teamId, binderId, folderId? }] }` | `202` | `400`; `403 not_submitter`, `destination_not_allowed`; `404`; `409 file_not_available`, `already_a_destination`, `too_many_destinations` | US-7 |
| `DELETE /docbridge/v1/files/{fileId}/destinations/{destinationId}` | – | `204`, also if it is already cancelled | `403 not_submitter`; `404`; `409 delivery_started` | US-7 |
| `POST /docbridge/v1/realtime/negotiate` | – | `200 { url, accessToken }` | | US-5 |

**Submission:**

```json
{
  "files": [
    { "name": "protocol-v3.pdf", "sizeBytes": 18234112, "contentType": "application/pdf", "sha256": "9f2c…e1" }
  ],
  "mappings": [
    { "fileIndex": 0, "destinations": [ { "teamId": "…", "binderId": "…", "folderId": null } ] }
  ]
}
```

- **Files have no IDs yet**, so a mapping points to a file by its position in `files`. `uploads` comes back in the same order.
- **Validation.** The whole batch is rejected if one item is wrong: 1 to 100 files; 1 to 20 different destinations; every file has at least one and none twice; type PDF, DOCX, XLSX, PNG or JPG by both the declared type and the extension; 1 byte to 1 GB (2^30 bytes); file name of 1 to 255 characters; SHA-256 of 64 hex characters. Then one call to `destinations/check`; `403` names the refused destinations by their position.
- **Repeated key.** The answer has fresh links for the files that still wait for their upload, and `uploadUrl: null` for the others.
- **Who sees a job.** The submitter, and members of at least one current destination team. For everyone else it is `404`.
- **`counts`** has a number per task status. **`status`** is calculated as in §3.4. Until the tasks are created, `taskCount` comes from the job and the list of tasks is empty.
- **`GET …/files` (new).** The list of tasks is paged and empty at first, but the client needs all files to continue an interrupted upload, to download and to change destinations. `state` is `waiting`, `verified` or `rejected` (§3.4). `sha256` lets the client check that the user picked the same file again.
- **`stagingUntil`** is `completedAt` plus 30 days, and null while the job is active.
- **Status updates.** The three `GET` routes of jobs take the header `X-Connection-Id`. The API adds this SignalR connection to the groups of the jobs it returns, before it reads their statuses ([ADR-013](./ADRs/ADR-013-real-time-status.md)). The client sends the header only on the first read after it connects or opens a page, not when it re-reads the counts.

### 4.5 Messages and events

| Queue or event | Producer | Consumer | Payload | If it arrives twice |
|---|---|---|---|---|
| `jobs` | DocBridge API, Timer AF | Creator AF | `{ jobId }` | Creates only the missing tasks |
| `upload-events` | Event Grid (`BlobCreated`), Timer AF; locally `blob-event-relay` | Imp. AF | Event Grid event; the blob name gives the job and the file | Ignored if the file has a result for the same ETag |
| `tasks` | Creator AF, Imp. AF, Delivery AF (retry), Timer AF | Delivery AF | `{ taskId }` | The claim returns no row, and the message is dropped |
| Dead-letter queue of each | Service Bus, after 10 attempts to process a message | Dead-letter AF | The original message | Tasks that are already final are not changed |
| SignalR `tasksChanged`, group `job-{jobId}` | All workers, DocBridge API | Client | `{ jobId, tasks: [{ taskId, status, failureReason }] }`, up to 100 tasks per message | Shows the same status again |

Messages carry no names and no file content ([ADR-007](./ADRs/ADR-007-asynchronous-delivery.md), [ADR-013](./ADRs/ADR-013-real-time-status.md)). The client does not know a task that was just created, so for an unknown `taskId` it reads the list of tasks again.

### 4.6 Gateway

The Gateway has no routes of its own. It looks at the beginning of the path, checks the request and passes it on to the service:

- **Where to:** `/auth/*` → Auth Service, `/dms/*` → DMS Service, `/docbridge/*` → DocBridge API
- **Without a JWT:** only `login`, `refresh` and `/auth/.well-known/*`
- **With the administrator role:** `/{service}/v1/admin/*`, otherwise `403`
- **Never:** `/{service}/v1/internal/*` and unknown paths, always `404`
- **Everything else:** with a valid JWT, otherwise `401`
- **Limits (new):** `login` 10 requests per minute per IP address, other requests without a JWT 60 per minute per IP address, requests with a JWT 300 per minute per user. All are configuration. They are counted in the memory of each replica, so with two replicas the real limit is up to twice as high, which is enough for Release 1
- **CORS:** only the origin of the SPA, with credentials
- **Body:** at most 1 MB, files never pass through the Gateway

---

## 5. Release 1

Estimates are in working days of **one full-stack engineer**. They include the tests of the step and no reserve. They are judgements based on the previous version of this document, not measurements.

The steps go in the order of the work. The early checks (step 5) come before the pipeline, because their results can change an ADR.

### Foundation

**1 - Solution and local environment (3 days)**
- Create the layout of §2.2: .NET 10 projects, nullable types and warnings as errors, the client with Vite.
- `docker-compose.yml`: PostgreSQL 16 with three databases, Azurite, Service Bus emulator with the three queues (10 attempts per message), SignalR emulator, the Gateway, the three services, both Function apps, the client and `blob-event-relay`. Settings come from `.env`.
- `blob-event-relay` lists new blobs in the local staging and puts an event shaped like `BlobCreated` into `upload-events`.
- Done when: `docker compose up` on a clean machine starts everything, and every service answers its health check.
- Source: Blueprint §3 Operability, ADR-002, ADR-008

**2 - Test harness and CI (2 days)**
- xUnit fixtures with Testcontainers for PostgreSQL, Azurite and the Service Bus emulator; a fake DMS for tests of the workers.
- `ci.yml` on every pull request: build, tests of the server and the client, build of the client.
- Depends on: 1
- Done when: one sample integration test uses all three containers in CI.
- Source: §7.4

**3 - Infrastructure as code (5.5 days)**
- Bicep modules of §2.2 with the region and the environment as parameters. Network with a subnet each for the Gateway, the Container Apps environment and the Function apps; private DNS zones.
- Internal Container Apps environment; ingress of the services visible to the network; PostgreSQL with its own key set at creation and `citext` allowed; staging (CORS only for the SPA) and the documents account (private); Event Grid with a dead-letter container; Service Bus and staging with keys switched off.
- One Managed Identity per component, with rights only to its own database, secrets and queues.
- Depends on: 1, and on the decision where the Gateway runs (§8, Q1)
- Done when: dev is created from nothing by one command, and running it again changes nothing.
- Source: ADR-004, ADR-005, ADR-006, ADR-014, ADR-018, ADR-020, ADR-022

**4 - Deployment pipeline (2.5 days)**
- `deploy.yml` in the order of ADR-020: test → images → Bicep → migrations as Container Apps jobs → new revisions, Function apps, SPA. Sign-in through OpenID Connect.
- Dev is deployed on every merge to `main`, prod after a manual approval.
- Depends on: 2, 3
- Done when: a merge reaches dev without a manual step, and a failed migration stops the deployment.
- Source: ADR-020

**5 - Early checks (3 days)**
- Throwaway code that answers the open points of the ADRs:

| Check | If it fails | Source |
|---|---|---|
| 1 GB through one request from a Function app to a service in the internal environment, within 240 seconds, ten times in a row | Option 2 of ADR-021 and a new ADR | ADR-021 |
| A function on Flex Consumption receives a Service Bus message and calls a service in the internal environment | Review ADR-022 and ADR-003 | ADR-022 |
| The Burstable tier accepts our own encryption key | Dev uses Microsoft-managed keys | ADR-018 |
| The Service Bus emulator delivers scheduled messages | Locally a retry is sent by Timer AF instead | ADR-014 |
| The SignalR emulator supports groups | Locally the client re-reads the job every few seconds | ADR-013 |
| The Service Bus emulator allows 10 connections, and the whole local setup fits | Workers share connections, or some of them start only when needed | [Emulator limits](https://learn.microsoft.com/en-us/azure/service-bus-messaging/overview-emulator) |

- Depends on: 1, 4
- Done when: every row has a result, written into its ADR or, for the last row, into this document.

### Auth Service and DMS Service

**6 - Users and sign-in (3.5 days)**
- Tables and rules of §3.1. Sign-in with the lock after failed attempts and the same answer for every refusal.
- User administration of §4.2: creation in two steps, disabling, giving and taking away the role, a new password. Protection of super administrators.
- Depends on: 2. Uses a fake DMS until step 8
- Done when: a user whose teams could not be stored cannot sign in, and the repeated request activates them; two super administrators who disable each other at the same moment leave one active.
- Source: US-1, US-2, ADR-016

**7 - Tokens (3 days)**
- Signing through Key Vault, so that the private key never leaves it; locally with a key file. OpenID configuration and public keys, with the previous key kept after a rotation.
- Session cookie, renewal with rotation, detection of a stolen token, the 10-second allowance for two tabs, sign-out.
- Service tokens for `delivery-af`; Auth Service issues its own token itself.
- `JwtValidation`: validation of signature, expiry, issuer and audience; policies for users and for scopes.
- Depends on: 6
- Done when: each service rejects an expired token, a changed token and a token without its audience.
- Source: US-1, ADR-005, ADR-016

**8 - Teams, binders and folders (3 days)**
- Tables and rules of §3.2. Routes for browsing, `destinations/check` in one query, `PUT /dms/v1/internal/users/{userId}/teams`.
- Depends on: 7
- Done when: browsing and the check refuse another team, a folder of another binder and a team without DocBridge (the check only); 20 destinations are checked in one query.
- Source: US-3, US-4, ADR-016

**9 - Receiving documents (2.5 days)**
- `POST /dms/v1/internal/documents`: checks before the bytes, streaming in blocks with SHA-256, blocks committed only if the hash matches, one document per task. The size limit of the web server is raised for this route only.
- Depends on: 5, 8
- Done when: a wrong hash or a broken connection leaves no document; two parallel requests of one task give one document; the memory of the service does not grow with the file size.
- Source: US-4, ADR-010, ADR-021

**10 - Administration of the DMS (2 days)**
- Admin routes of §4.3, the last-team rule, unique names, the region from the deployment settings.
- Depends on: 8
- Done when: two parallel requests cannot remove a user from their last team.
- Source: US-2, ADR-016, ADR-017

**11 - Initial data (1 day)**
- `seed` commands of Auth Service and the DMS Service (§2.3), run as Container Apps jobs. Prod gets the two super administrators and the client `delivery-af`.
- Depends on: 7, 8
- Done when: running it twice creates nothing twice, and a super administrator can sign in to a fresh environment.
- Source: ADR-016, ADR-020

### Gateway and SPA

**12 - Gateway (3 days)**
- YARP with the rules of §4.6, JWT and role checks, limits, CORS, body size, health checks. The address of the client is taken from `X-Forwarded-For` only when the request comes from our own ingress; otherwise anyone could bypass the limit per IP address.
- Depends on: 7
- Done when: a test goes through all routes of §4: without a token the answer is `401`, on `/admin/` without the role `403`, on `/internal/` always `404`.
- Source: ADR-005

**13 - SPA shell and sign-in (3 days)**
- Routing, sign-in, sign-out and password change. The API client renews the token once after a `401` and repeats the request.
- An empty state for a user without a team that has DocBridge. Security headers in `staticwebapp.config.json`.
- Depends on: 12. In the cloud also on the domain (§8, Q2)
- Done when: a user signs in, reloads the page and stays signed in, locally and in dev.
- Source: US-1, ADR-019

### US-3: Browse destinations

**14 - Destination browser (2 days)**
- Tree of teams, binders and folders; every level loads when it is opened; several destinations can be selected. Empty and error states.
- Depends on: 8, 13
- Done when: the first level opens in under 1 second for a user with 50 teams in dev.
- Source: US-3, JS-1

### US-4: Distribute a batch

**15 - DocBridge database and rules (2.5 days)**
- Tables of §3.3. In `DocBridge.Core`: the transitions of ADR-009, job status, limits, failure codes. In `DocBridge.Data`: job lock, claim, completion of a job.
- Depends on: 2
- Done when: every transition that is not in ADR-009 is refused in a test.
- Source: ADR-006, ADR-009

**16 - Submission (4.5 days)**
- `POST /docbridge/v1/jobs`: validation → `destinations/check` with the JWT of the user → the job, its files and destinations in one transaction → message → `queued_at` → one upload link per file. If the message cannot be sent, the answer is still `201`, and Timer AF sends it later.
- Upload links: create and write on one blob, HTTPS only, valid until the deadline plus 15 minutes. The delegation key is requested for 3 days and renewed daily, because a link stops working when its key expires **(new)**. The key is cached, so signing 100 links needs no network call.
- `POST /docbridge/v1/files/{fileId}/upload-url`.
- Depends on: 8, 15
- Done when: a batch of 100 files and 20 destinations is accepted in under 500 ms in dev; the same key sent twice gives one job.
- Source: US-4, JS-2, JS-3, ADR-007, ADR-008

**17 - File selection, checksums and mapping (4 days)**
- File picker and drag-and-drop with the limits of §4.4. SHA-256 in a Web Worker, in parts of 8 MB, with progress.
- Table of files and destinations with "assign to all". Submitting is possible when every file has a destination and a checksum.
- Depends on: 14
- Done when: the page stays responsive while a 1 GB file is being hashed.
- Source: US-4, JS-2, ADR-010

**18 - Upload (3 days)**
- Direct upload in blocks of 8 MB, 4 files at a time, with progress per file and a warning before the tab is closed.
- Continue after the tab was closed: open the job, pick the files again, compare their checksums, get new links and upload them from the beginning.
- Depends on: 16, 17
- Done when: a batch interrupted in the middle is finished after reopening the job.
- Source: US-4, ADR-008

**19 - Creator AF (2 days)**
- Under the job lock: create the missing tasks from the mapping, move tasks of verified files to pending, fail tasks of rejected files, set `tasks_created_at`. After the commit: send messages, set `sent_at`, publish statuses, check whether the job is complete.
- Depends on: 15, 16
- Done when: a repeated message changes nothing, and 2,000 tasks are created from one message.
- Source: US-4, ADR-007, ADR-009

**20 - Imp. AF (4 days)**
- Before the lock: read the blob once and check size, type by content and SHA-256. DOCX and XLSX are ZIP files, so the entries `word/` or `xl/` are checked too.
- A blob committed after the deadline is deleted and the file rejected as `not_uploaded`. The same ETag again is ignored; a new ETag on a verified file makes it rejected as `file_changed`.
- Under the lock: store the result, move the waiting tasks of the file to pending or failed. After the commit: as in step 19.
- Depends on: 15, 19
- Done when: Creator AF and Imp. AF run in both orders and in parallel, 200 times, and every task is queued exactly once.
- Source: US-4, JS-8, ADR-009, ADR-010, ADR-011

**21 - Delivery AF: the delivery (4 days)**
- Claim (§3.4) for 10 minutes, extended every 2 minutes **(new)**. The lock of the Service Bus message is renewed for up to 30 minutes.
- Read the blob with `If-Match`, send it to the DMS while calculating SHA-256, store the document ID and the integrity result, complete the job if it was the last task.
- The service token is kept until 5 minutes before it expires.
- Depends on: 9, 11, 20
- Done when: after a worker is killed in the middle, another one finishes the task and the DMS has one document.
- Source: US-4, JS-8, ADR-007, ADR-009, ADR-010, ADR-021

**22 - Delivery AF: failures and load (3 days)**
- Classification of failures: `403`, `404`, `422` of the DMS and `412` of the blob are permanent; everything else is transient, also a `401`. Retries after 1, 5 and 15 minutes by a scheduled message; after the 4th attempt the task fails.
- At most 10 instances with 4 deliveries each, so 40 at a time. If one delivery takes 20 seconds, 2,000 tasks take about 17 minutes. Both values are configuration. `maxConcurrentCalls` is multiplied by the number of cores of an instance, so it is set for the chosen size.
- Depends on: 21
- Done when: a DMS that fails three times and then works gives a completed task; one failed delivery does not stop the others.
- Source: US-4, JS-5, ADR-007, ADR-014

**23 - Timer AF (3.5 days)**
- Every 5 minutes, in batches: files past the deadline, after looking for them in staging: the file is rejected and its tasks fail; jobs and tasks that were not queued; expired claims; jobs left open; files older than 30 days after completion.
- Depends on: 20, 21
- Done when: each of the five duties has a test that first creates the broken state, and a second run changes nothing.
- Source: US-4, US-6, ADR-011

**24 - Dead-letter AF (2 days)**
- One function per dead-letter queue, with the final statuses of ADR-014. For a Jobs message it also sets `tasks_created_at` and completes the job if nothing is left.
- Depends on: 19, 20, 21
- Done when: a message that cannot be processed in any of the three queues ends with a final status and a reason.
- Source: US-4, JS-5, ADR-014

### US-5: Track deliveries

**25 - Reading jobs (3 days)**
- The four `GET` routes of §4.4. Teams of the user from the DMS, kept for 60 seconds. The counts of a page of jobs come from one query.
- Depends on: 15, 8
- Done when: a job is visible to the submitter and the members of its teams, and `404` for everyone else; a cancelled destination gives no access.
- Source: US-5, JS-4, JS-5, JS-6, ADR-016

**26 - Status updates (3 days)**
- `negotiate`, groups per job through `X-Connection-Id`, publishing from every worker and the API after the commit, up to 100 tasks per message. A failed publication is logged and does not stop the work.
- Depends on: 25, 19
- Done when: a status changed by any worker appears on the page without an action of the user, and a client that lost its connection shows the right statuses after it reconnects.
- Source: US-5, JS-4, ADR-013

**27 - Jobs in the SPA (3 days)**
- Lists of active and past jobs with the name of the submitter. A page of the job: files, destinations, status, reason, integrity result. Counts are re-read at most every 2 seconds.
- Depends on: 13, 26
- Done when: a job with 2,000 tasks opens and updates without freezing the page.
- Source: US-5, JS-4, JS-5, JS-6, JS-8

### US-6: Retrieve a file

**28 - Download link (2 days)**
- Checks of ADR-015, a link to one blob for 120 seconds with the original file name. Every issued link is logged with the user, the file, the job and the time.
- Depends on: 25
- Done when: every refusal gives the same `404`, and a file sent to two teams can be downloaded by members of both.
- Source: US-6, JS-7, ADR-015

**29 - Download in the SPA (0.5 days)**
- A button for every file that can be downloaded, and a message if it is no longer available.
- Depends on: 27, 28
- Done when: the browser saves the file under its original name.
- Source: US-6, JS-7

### US-7: Change destinations

**30 - Changing destinations (3.5 days)**
- Adding: check the submitter, ask the DMS, then under the lock check the file, the limit and repeated destinations, write the change with a new `revision` (§3.3), and send the message after the commit.
- Removing: under the lock cancel the task if its delivery has not started, or create it as cancelled if it does not exist yet; take the destination out of the job; complete the job if nothing is left.
- Depends on: 16, 19, 21
- Done when: a removal and a claim at the same moment give exactly one winner; two parallel additions cannot exceed 20 destinations; a completed job becomes active again and its 30 days start anew.
- Source: US-7, JS-9, ADR-012

**31 - Changing destinations in the SPA (1.5 days)**
- Add with the destination browser of step 14, remove with a confirmation. Shown only to the submitter. If the delivery has started in the meantime, the page explains it and shows the new status.
- Depends on: 27, 30
- Done when: both actions work from the page of the job, and a cancelled destination stays visible in the history.
- Source: US-7, JS-9

### Admin section

**32 - Users and teams (3 days)**
- Users: create with teams, disable, role, new password. Teams: create, rename, turn DocBridge on or off, members. Actions on a super administrator are shown only to another one.
- A warning when a user without teams loses the administrator role: they will see no destinations until they are added to a team.
- Depends on: 10, 13
- Done when: a new hospital with a user is set up only through the pages, and that user signs in.
- Source: US-2, JS-10

**33 - Binders and folders (1.5 days)**
- Create and rename binders and nested folders.
- Depends on: 32
- Done when: a new folder appears in the destination browser of a member.
- Source: US-2

### Launch

**34 - Metrics and alerts (2 days)**
- OpenTelemetry in all services and workers; one dashboard; the alerts of §7.5.
- Depends on: 24
- Done when: every alert was triggered once on purpose in dev.
- Source: Blueprint §8, ADR-014

**35 - Smoke test and acceptance batch (2 days)**
- `tools/smoke-test`: sign in, submit, upload, wait until the job is completed, compare the checksums. The number of files and destinations is a parameter. It runs locally and after every deployment to dev.
- The acceptance batch of 100 files and 20 destinations in dev with the same tool.
- Depends on: 30, 34
- Done when: all 2,000 deliveries of the batch are completed.
- Source: Blueprint §3, §8

**36 - Launch (1 day)**
- The plan of §7.5.
- Depends on: all steps
- Done when: all teams have DocBridge turned on, and the metrics of Blueprint §8 are met.

### Release 1 total

| Area | Steps | Days |
|---|---|---|
| Foundation | 1–5 | 16 |
| Auth Service and DMS Service | 6–11 | 15 |
| Gateway and SPA | 12–13 | 6 |
| US-3 Browse destinations | 14 | 2 |
| US-4 Distribute a batch | 15–24 | 32.5 |
| US-5 Track deliveries | 25–27 | 9 |
| US-6 Retrieve a file | 28–29 | 2.5 |
| US-7 Change destinations | 30–31 | 5 |
| Admin section | 32–33 | 4.5 |
| Launch | 34–36 | 5 |
| **Total** | **36** | **97.5** |

97.5 working days are about 19.5 weeks for one engineer.

---

## 6. Release 2

An outline only. The estimates are rough, and each item gets its own steps after Release 1. "ADR" means that a decision is missing.

| # | Feature | Approach | Days | ADR |
|---|---|---|---|---|
| R2-1 | Several regions | A second data plane with its own staging, workers and document storage; one upload link per region a file goes to. The direction is described in ADR-017 | 12 | Yes |
| R2-2 | End-to-end tests in the browser and load tests | Playwright for US-1 to US-7; load tests against the design targets: 90,000 deliveries per day and 200 concurrent users | 8 | No |
| R2-3 | File deletion everywhere | Delete the staged file and every delivered copy, also when a document is deleted in the DMS. The only call from the DMS to DocBridge | 8 | Yes |
| R2-4 | Job cancellation | Cancel all tasks whose delivery has not started, in the same way as US-7 | 3 | Yes: what happens to delivered copies |
| R2-5 | Re-run failed tasks | A new task for a failed one while its file is in staging | 3 | Yes: the unique index of §3.3 counts failed tasks |
| R2-6 | Reports | Summary per destination; export of a job with statuses, reasons and checksums | 5 | No |
| R2-7 | Limits per organization | Counters shared by all replicas of the Gateway | 3 | Yes: where the counters live |
| R2-8 | Logs with correlation IDs | One trace from the submission to every delivery, through the queues | 4 | No |
| R2-9 | Permissions per binder | Rights on a binder on top of the team membership | 6 | Yes |
| | **Total (rough)** | | **52** | |

---

## 7. Not only the happy path

### 7.1 Concurrency

| Situation | What happens | Source |
|---|---|---|
| Creator AF and Imp. AF work on one job at the same time | Both lock the job row. The second one sees the result of the first and moves the task to pending, so it is queued once | ADR-009 |
| 100 files of one job are verified at once | The file is read and hashed before the lock. Only a few short statements run under it | ADR-009 |
| The same message arrives twice | See the last column of §4.5 | ADR-007 |
| Two workers take the same task | The claim gives a row to only one of them | ADR-009, §3.4 |
| A worker crashes while delivering | The claim expires. The next delivery of the message or Timer AF takes the task over | ADR-009, ADR-011 |
| A worker crashes after the DMS stored the document | The next attempt sends the same task ID and gets the existing document | ADR-021 |
| A worker lost its claim but goes on | Its result is refused, because the number of the attempt has changed | §3.4 |
| The last two tasks finish at the same moment | Each worker checks the job after its own commit and under the job lock, so one of them sees both | §3.4 |
| The user removes a destination while its delivery starts | One conditional update wins. If it is the delivery, the user gets `409 delivery_started` | ADR-012 |
| Two quick additions of destinations | The lock keeps the limit. `revision` keeps the second message from being forgotten | ADR-012, §3.3 |
| A destination is added while the job completes | Both take the job lock. The job either stays active or becomes active again | ADR-012, §3.4 |
| A destination is added while the 30 days end | Both take the job lock. If Timer AF was first, the answer is `409 file_not_available` | ADR-011 |
| A file is overwritten after verification | Delivery AF reads only the verified version. The unfinished tasks fail with "file changed after verification" | ADR-010 |
| A file is overwritten **during** its delivery | The task fails, although the verified version may already have reached the DMS. **Accepted (new):** it needs someone who holds the upload link and uploads again | ADR-010 |
| The file arrives in time, but Imp. AF is late | The arrival time of the blob decides | ADR-011 |
| The submitter leaves the team before the delivery | The DMS answers `403`, and the task fails with "permission denied" | ADR-016 |
| Two administrators remove a user from their last two teams | The rows of the user are locked, and the second one gets `409 last_team` | §3.2 |
| Two super administrators disable each other | The second one is already disabled when it is checked, and gets `403` | §3.1 |

### 7.2 Failure modes

| What is down | Effect | Handling | Recovery |
|---|---|---|---|
| Gateway | The whole API is down. Uploads that have a link and deliveries go on | At least two replicas if it runs on Container Apps | By the platform; on a single virtual machine only after a restart (§8, Q1) |
| Auth Service | No sign-in and no renewal. Issued tokens work for up to 15 minutes | The public keys and service tokens are cached | New deliveries stop when the service token expires, then they are retried |
| DMS Service | No browsing, submission, added destinations or creation of users: `503`. The job list and downloads work for up to 60 seconds from the cache | Nothing is stored for a refused submission. Deliveries are retried after 1, 5 and 15 minutes | An outage of more than about 21 minutes gives "retries exhausted". **Accepted for Release 1:** the user submits these files again; re-running comes with R2-5 |
| PostgreSQL | All three services answer `503` | The workers do not complete their messages, and Service Bus delivers them again | After 10 attempts a message goes to the dead-letter queue, and Dead-letter AF gives a final status when the database is back |
| Service Bus | A submission is stored but not queued | The answer is still `201` | Timer AF sends the message later |
| Crash between commit and message | A job or a task without a message | `queued_at` or `sent_at` stays empty | Timer AF, 2 minutes later at the earliest |
| Event Grid loses or delays an event | An uploaded file is not verified | Undelivered events go to a separate container | Timer AF finds the file in staging at the deadline, so in the worst case 24 hours later |
| Staging | No uploads, downloads or verification | The browser and the workers repeat | The upload goes on with a new link until the deadline |
| SignalR Service | No live statuses | Publishing never stops the work | The client reads the job again after it reconnects |
| Key Vault | No new tokens. If the encryption keys stay unavailable, storage and PostgreSQL stop | Soft delete and purge protection | Restore the key or the access to it (ADR-018) |
| Dead-letter AF itself fails | Tasks stay without a final status | The alert on a dead-letter queue that is not empty | By hand, then the message is processed again |

A crash between storing the bytes and writing the row in `documents` leaves a blob that no document points to. It is not visible to anyone, and the next attempt stores a new one. **Accepted (new)** for Release 1.

### 7.3 Security and access

| Action | No token | Member of a team | Submitter | Administrator | Our components |
|---|---|---|---|---|---|
| Sign in, renew the session | Yes | Yes | Yes | Yes | – |
| Change the own password | – | Yes | Yes | Yes | – |
| Browse destinations | – | Own teams | – | – | – |
| Submit to a destination | – | Own teams with DocBridge | – | – | – |
| See a job | – | If it goes to one of their teams | Yes | – | – |
| Get an upload link, change destinations | – | `403` | Yes | – | – |
| Download a file | – | If **the file** goes to one of their teams | Same rule | – | – |
| Manage users, teams, binders, folders | – | – | – | Yes | – |
| Disable or set a password for a super administrator | – | – | – | Only another super administrator | – |
| Add a new user to teams | – | – | – | Through Auth Service | Auth Service |
| Store a document | – | – | – | – | Delivery AF |

An administrator who is also a member of a team has the rights of a member there, and no more.

- **Existence is not revealed.** Jobs and files of others are `404`. Destinations of others are `403`, with the same answer as for one that does not exist.
- **Secrets** are only in Key Vault, and each component reads only its own. GitHub holds none (ADR-020).
- **Links** open one blob for one action and are signed without a storage key (ADR-008, ADR-015).
- **Logs (new)** never contain passwords, tokens, links or file names: a link in a log would open the file.

**Accepted risks**

| Risk | Why we accept it | How it is reduced |
|---|---|---|
| A disabled user or a former administrator keeps access for up to 15 minutes | Checking every request in Auth Service would tie all services to it | Short tokens; the session ends at once |
| A user who left a team sees its jobs for up to 60 seconds more | One call to the DMS per read is too slow | Submitting and delivering never use the cache |
| The administrator knows the first password of a user | No emails in Release 1 | The user can change it; every change is in the log |
| Someone can lock the sign-in of a user by guessing | Without the lock passwords could be guessed | The limit per IP address; a new password removes the lock |
| Files are not scanned for viruses **(new)** | It is not in the Blueprint | Only five file types, checked by content; a download is saved, not opened |
| The role is checked only at the Gateway | ADR-005 | Admin routes cannot be reached from the internet past the Gateway |

### 7.4 Testing

**Unit tests**
- Transitions of a task, allowed and forbidden; status of a job for every combination of task statuses.
- Limits: 0, 1, 100 and 101 files; 20 and 21 destinations; 1 GB and one byte more; wrong types and checksums.
- Type by content for every supported type, and for a renamed `.exe`.
- Classification of failures, delays of retries, permissions and expiry of links.
- Client: mapping, checksum of known data, states of an upload.

**Integration tests** (PostgreSQL, Azurite and Service Bus emulator in containers)
- Every row of §7.1 has a test. The most important ones run many times in parallel: Creator AF against Imp. AF, removal against claim, two last tasks, addition against completion.
- Every rule in the tables of §3 has a test that tries to break it.
- Access: every row of §7.3 for a member, a stranger and an administrator.
- Repeated messages for every queue, and one unprocessable message for every queue.
- The five duties of Timer AF.
- One failed delivery does not stop the others (Blueprint §8).

**Smoke test**: step 35, locally and after every deployment to dev.

**By hand, before the launch**
- A file of 1 GB; a closed tab in the middle of an upload.
- The whole path of a new hospital: team, binders, user, first sign-in, batch, download, change of destinations.

Tests in the browser and load tests are in Release 2 (R2-2). Until then the performance targets are checked by the acceptance batch and by the metrics in production.

### 7.5 Launch

- **Data migration.** None, the system is new. Prod starts with two super administrators.
- **Switch.** `teams.docbridge_enabled`. A team without it is not offered as a destination.
- **Rollout.**
  1. The acceptance batch of 100 files and 20 destinations passes in dev.
  2. The client confirms that the documents of all teams may be stored in the chosen region (ADR-017).
  3. Prod is deployed, and DocBridge is turned on for one team.
  4. The team sends an acceptance batch of its own. All deliveries are completed, and there are no alerts.
  5. DocBridge is turned on for the other teams.
- **Rollback.** The previous revision of a service and the previous package of the Function apps are deployed again. Migrations work with the old code (ADR-020). To stop new submissions without a deployment, turn DocBridge off for the teams; accepted deliveries are finished.

| Alert | Threshold | Goal in the Blueprint |
|---|---|---|
| Dead-letter queue not empty | More than 0 messages for 5 minutes | No silent file loss |
| Failure rate | More than 0.1% of the finished tasks of verified files in 24 hours, by the codes of §3.4 | Delivery failure rate |
| Slow submission | p99 above 500 ms in 15 minutes | Job submission latency |
| Slow destination browser | p95 of `GET /dms/v1/teams` above 1 second in 15 minutes | Destination browser load time |
| Stuck work | A task pending for 2 hours after `next_attempt_at` (several full batches in a row can take more than an hour), or a job not queued for 10 minutes | Every delivery ends with a final status |
| Availability | The health check of the Gateway fails for 5 minutes | Design target of 99.9% |
| Encryption keys | Any refused access to a key | Encryption at rest |

---

## 8. Open questions and risks

| # | Question or risk | Affects | Owner |
|---|---|---|---|
| Q1 | Where does the Gateway run: Container Apps or a virtual machine? Needed before the first deployment (ADR-005) | Step 3 | Artyom |
| Q2 | Which domain do we use? Needed before the first sign-in in the cloud (§2.3) | Steps 3, 13 | Artyom |
| Q3 | May the documents of all teams be stored in one region, and in which one? (ADR-017) | Step 3, launch | Client |
| Q4 | Which GitHub plan do we have? It decides whether prod can wait for an approval in GitHub (ADR-020) | Step 4 | Artyom |
| R1 | A file of 1 GB may not reach the DMS within 240 seconds | Steps 5, 9, 21 | Artyom; the fallback is in ADR-021 |
| R2 | The parts of the platform are documented one by one, but not together (ADR-022) | Steps 3, 5 | Artyom |
| R3 | The performance targets are not load-tested before the launch | Launch | Rollout by one team, alerts, R2-2 |
| R4 | The plan has one engineer and no reserve | All steps | Review the estimates after step 5 and after US-4 |
