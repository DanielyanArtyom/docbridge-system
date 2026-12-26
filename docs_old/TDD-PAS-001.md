# PAS-001 - DocBridge Technical Design

| Field | Value |
|---|---|
| Document Type | Technical Design Document (TDD) |
| Status | Draft |
| Blueprint | [PAS-001 - DocBridge Blueprint](./blueprint-pas-1.md) |
| Decisions | [Architecture Decision Records](./ADR/README.md) (ADR-001 to ADR-020) |
| Collaborators | Artyom Danielyan |
| Last Updated | 26.12.2026 |

### Change Log

| Version | Changes | Date | Author |
|---|---|---|---|
| 1 | Initial draft: Release 1 walkthroughs, data model, API contracts, non-happy-path sections, Release 2 outline | 09.12.2026 | Artyom |
| 2 | Service boundaries: users live only in Auth Service and are created by an administrator with their teams; the DMS owns teams, membership and the DocBridge flag; access by team membership only; the browser reads destinations from the DMS through the Gateway; new jobs, files and DMS contracts | 26.12.2026 | Artyom |

---

## How to read this document

The Blueprint defines what we build and why; this TDD defines how. Every step traces to a user story (US), a job story (JS) or an ADR in the Blueprint. A step or detail that is **not** in the Blueprint or the ADRs is marked **(new)**: it was decided during the TDD reviews on 09.12.2026 and 26.12.2026, and the reason is given next to it.

Estimates are in working days for **one full-stack engineer**. Each estimate includes the unit tests for that step and the integration tests for the parts it touches. The total is copied into [Blueprint §8 Releases](./blueprint-pas-1.md#8-releases); this document holds the breakdown.

---

## 1. Scope changes vs. the Blueprint

The TDD review changed several assumptions of the Blueprint and the ADRs. This table records the differences. The review of 26.12.2026 updated the Blueprint and the affected ADRs in place (all are still Proposed), so S2, S4 and S5 are no longer differences; their rows stay because the steps refer to them.

| # | Blueprint / ADR says | Release 1 does | Why |
|---|---|---|---|
| S1 | The DMS is the client's existing platform; DocBridge only calls its API (Blueprint §2, §5, ADR-001, ADR-016) | **(new)** We build the DMS Service ourselves, as a separate .NET service with its own database and storage, plus an admin UI. Nothing in Release 1 is external | Decided at TDD review. The service boundaries of ADR-001 are kept: DocBridge reaches the DMS only through its API |
| S2 | Users sign up themselves and link a DMS account (earlier ADR-016) | **Resolved 26.12.2026.** An administrator creates each user together with their teams and an initial password, which the user can change. There is no sign-up and no account linking: the DMS stores the Auth user ID | Blueprint §2, ADR-005 and ADR-016 updated |
| S3 | A data plane per DMS region, US and EU (ADR-017) | **(new)** One region in Release 1. Code, schema and Bicep are region-aware (`region` column, regional modules); the second region ships in Release 2 | Residency is not confirmed by the client (Blueprint §7); one region halves the infrastructure of the first release |
| S4 | Access to a binder depends on the user's permission list (earlier Blueprint §2) | **Resolved 26.12.2026.** Team membership is the entire authorization model of Release 1: a member reads and uploads in every binder of the team. No roles, no per-user overrides. Per-binder permissions arrive in Release 2 | Blueprint §2 updated |
| S5 | Download rule: JS-7 / US-4 (any member of the submitter's team) vs. ADR-015 (per file) | **Resolved 26.12.2026.** ADR-015 rule: a user may download a file if they are a member of at least one team the file was sent to, even if it was also sent to other teams | Blueprint JS-7 and US-4 updated |
| S6 | Upload deadline value open, proposed 24 h (ADR-011) | 24 h from submission, configurable (`Upload__DeadlineHours`). The upload SAS expires at deadline + 15 min | Decided at TDD review |
| S7 | Integrity, E2E and load verification of every DoD item (§3) | **(new)** Release 1 ships with unit and integration tests only. E2E and load tests move to Release 2 | Decided at TDD review. Consequence: the performance items of the DoD are verified by production metrics during the pilot, not by a load test before it (see §7.4) |
| S8 | Blueprint §8 Releases is empty | Release 1: Core and Release 2 as described here | Totals are copied back to the Blueprint |

---

## 2. Tech stack and solution layout

| Layer | Choice | Source |
|---|---|---|
| Runtime | .NET 10 (LTS) | ADR-002; version **(new)** |
| HTTP services | ASP.NET Core with **Controllers (MVC)**; Auth Service, DocBridge API and DMS Service each a container on Azure Container Apps | ADR-001, ADR-004; style **(new)** |
| Workers | Azure Functions, Flex Consumption plan, isolated worker model | ADR-003 |
| Data access | EF Core + Npgsql; raw SQL only for locks and conditional updates | ADR-006 |
| Databases | Azure Database for PostgreSQL Flexible Server: Auth DB, DocBridge DB, DMS DB **(new)**, one shared server, one role per service | ADR-006 |
| Messaging | Azure Service Bus (Standard): `jobs`, `upload-events`, `tasks`, `removals`, each with its dead-letter queue | ADR-007, ADR-012, ADR-014 |
| Storage | Azure Blob Storage: `staging` account (DocBridge), `dms-documents` account **(new)**; customer-managed keys | ADR-008, ADR-018 |
| Real time | Azure SignalR Service, serverless mode | ADR-013 |
| Gateway | Azure API Management | ADR-005 |
| Web client | React + TypeScript + Vite on Azure Static Web Apps; `hash-wasm` (SHA-256 in a Web Worker), `@azure/storage-blob`, `@microsoft/signalr` | ADR-019, ADR-010; libraries **(new)** |
| IaC / CI/CD | Bicep, GitHub Actions with OIDC; dev and prod | ADR-020 |
| Observability | Application Insights through the Azure Monitor OpenTelemetry distro | **(new)** |
| Tests | xUnit, Testcontainers (PostgreSQL, Azurite, Service Bus emulator), Vitest | **(new)**, see §7.4 |

```
src/
  server/                          All .NET backend code (one solution: DocBridge.sln)
    DocBridge.Api/                 ASP.NET Core controllers: jobs, files, realtime, internal
    DocBridge.Functions/           Creator, Implementator, Delivery (+ removal handler), Timer, DeadLetter
    DocBridge.Core/                Domain: task state machine, validation, failure classification, aggregate status
    DocBridge.Data/                EF Core DbContext, migrations, SQL for locks and claims
    DocBridge.DmsClient/           Typed HTTP client for the DMS Service (forwarded user JWT; service token for deliveries)
    Auth.Service/                  Login, refresh, user administration, client credentials, JWKS
    Dms.Service/                   DMS service API, admin API, document-deleted outbox sender
    Shared.Security/               JWT validation setup, role/scope/claim constants
    tests/                         xUnit unit and integration test projects
  client/                          React SPA (Vite + TypeScript): the app and the /admin section
infra/
  main.bicep, modules/control-plane.bicep, modules/data-plane.bicep, modules/keyvault.bicep, ...
tools/
  blob-event-relay/              (new) dev-only: Azurite has no Event Grid, see step 1
docker-compose.yml
```

Business logic lives in `DocBridge.Core` and `DocBridge.Data`, not in function triggers or controllers, so that a worker can move to another host by rewiring only its trigger (ADR-003).

---

## 3. Data model

All three databases use only standard PostgreSQL features (ADR-006). Timestamps are `timestamptz` in UTC. Every schema change ships as an EF Core migration that works with both the old and the new code (ADR-020).

### 3.1 Auth DB (Auth Service)

The only place where users exist. `users` is authentication only: it proves who someone is. Whether a user can use DocBridge is derived from two facts in the DMS DB: `team_members` (is the user in this team) and `teams.docbridge_enabled` (is DocBridge turned on for this team). The other databases store only the user ID.

```sql
CREATE EXTENSION IF NOT EXISTS citext;          -- ships with PostgreSQL; allow-listed on Flexible Server (step 2)

CREATE TABLE users (
    id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),   -- the only user ID in the system, `sub` in the JWT
    email           citext UNIQUE NOT NULL,
    password_hash   text NOT NULL,              -- ASP.NET Core Identity PasswordHasher (PBKDF2)
    name            text NOT NULL,
    is_admin        boolean NOT NULL DEFAULT false,
    is_disabled     boolean NOT NULL DEFAULT false,
    activated_at    timestamptz,                -- (new) null until the DMS has stored the user's teams (step 7)
    created_at      timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE refresh_tokens (
    id              uuid PRIMARY KEY,
    user_id         uuid NOT NULL REFERENCES users(id),
    family_id       uuid NOT NULL,              -- one family per login; reuse of a rotated token revokes the family
    token_hash      bytea NOT NULL UNIQUE,      -- SHA-256 of the opaque token; the token itself is never stored
    expires_at      timestamptz NOT NULL,       -- 7 days
    rotated_at      timestamptz,
    revoked_at      timestamptz
);
CREATE INDEX ix_refresh_tokens_family ON refresh_tokens (family_id);
CREATE INDEX ix_refresh_tokens_user ON refresh_tokens (user_id);   -- revoke all sessions of a user

CREATE TABLE service_clients (                  -- OAuth client-credentials clients (ADR-012, ADR-016)
    id                  uuid PRIMARY KEY,
    client_id           text UNIQUE NOT NULL,   -- 'delivery-worker', 'auth-service', 'dms-service'
    client_secret_hash  text NOT NULL,
    scopes              text[] NOT NULL,        -- e.g. ['documents:ingest', 'documents:delete']
    created_at          timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE auth_audit (
    id              bigserial PRIMARY KEY,
    user_id         uuid,
    event           text NOT NULL,              -- user_created, user_disabled, login, login_failed, password_changed, password_reset, refresh_reuse, logout
    ip              inet,
    at              timestamptz NOT NULL DEFAULT now()
);
```

### 3.2 DocBridge DB (DocBridge API and workers)

The API stores a submission as **one job row** (ADR-007); the file and task rows are created later by the workers. A file row is upserted by whichever component touches the file first (Creator AF, Imp. AF or the deletion flow), always under the job row lock (ADR-009).

```sql
CREATE TYPE task_status AS ENUM ('awaiting_upload', 'pending', 'in_progress', 'completed', 'failed');

CREATE TABLE jobs (
    id                      uuid PRIMARY KEY,
    submitter_user_id       uuid NOT NULL,      -- users.id of Auth Service
    idempotency_key         text,               -- optional Idempotency-Key header of POST /jobs
    submission              jsonb NOT NULL,     -- files (id, name, type, size, sha256), mappings, destinations with region and names
    file_ids                uuid[] NOT NULL,    -- (new) finds the job of /files/{fileId} before its file row exists
    destination_team_ids    uuid[] NOT NULL,    -- for the visibility query (JS-6)
    task_count              int NOT NULL,       -- (new) number of file-destination pairs, known before Creator AF runs
    submitted_at            timestamptz NOT NULL DEFAULT now(),
    upload_deadline         timestamptz NOT NULL,  -- submitted_at + 24 h (S6)
    queued_at               timestamptz,        -- Jobs message sent (ADR-007)
    tasks_created_at        timestamptz,        -- Creator AF done (ADR-009)
    completed_at            timestamptz,        -- last task became final (ADR-011)
    failure_reason          text,               -- set by Dead-letter AF for a dead-lettered Jobs message
    staging_purged_at       timestamptz,        -- Timer AF deleted staged blobs (ADR-011)
    CONSTRAINT ux_jobs_idempotency UNIQUE (submitter_user_id, idempotency_key)
);
CREATE INDEX ix_jobs_teams ON jobs USING gin (destination_team_ids);
CREATE INDEX ix_jobs_files ON jobs USING gin (file_ids);
CREATE INDEX ix_jobs_submitter ON jobs (submitter_user_id, submitted_at DESC);
CREATE INDEX ix_jobs_unqueued ON jobs (submitted_at) WHERE queued_at IS NULL;
CREATE INDEX ix_jobs_awaiting_deadline ON jobs (upload_deadline) WHERE completed_at IS NULL;
CREATE INDEX ix_jobs_retention ON jobs (completed_at) WHERE staging_purged_at IS NULL;

CREATE TABLE files (
    id                  uuid PRIMARY KEY,       -- generated by the API at submission
    job_id              uuid NOT NULL REFERENCES jobs(id),
    file_name           text NOT NULL,          -- client's name, metadata only (ADR-008)
    content_type        text NOT NULL,
    size_bytes          bigint NOT NULL,
    sha256              bytea NOT NULL,         -- from the browser (ADR-010)
    region              text NOT NULL,          -- S3: always the single region in Release 1
    blob_name           text NOT NULL,          -- '{jobId}/{fileId}', generated by the server
    blob_etag           text,                   -- recorded at verification, used with If-Match (ADR-010)
    blob_committed_at   timestamptz,            -- arrival time decides vs. the deadline (ADR-011)
    verified_at         timestamptz,
    verification_error  text,
    deleted_at          timestamptz,            -- ADR-012
    deleted_by_user_id  uuid,
    staging_deleted_at  timestamptz
);
CREATE INDEX ix_files_job ON files (job_id);

CREATE TABLE tasks (
    id                  uuid PRIMARY KEY,
    job_id              uuid NOT NULL REFERENCES jobs(id),
    file_id             uuid NOT NULL REFERENCES files(id),
    destination_id      uuid NOT NULL,          -- DMS binder ID (root) or folder ID
    team_id             uuid NOT NULL,          -- for the download rule (ADR-015)
    binder_id           uuid NOT NULL,
    region              text NOT NULL,          -- the team's region, returned by the DMS at submission
    status              task_status NOT NULL,
    attempts            int NOT NULL DEFAULT 0, -- ADR-014: 4 attempts in total
    last_error          text,
    failure_reason      text,                   -- shown to the user (JS-5)
    sent_at             timestamptz,            -- Tasks message sent (ADR-009)
    lease_until         timestamptz,            -- (new) in-progress lease, see §7.1
    dms_document_id     uuid,                   -- ADR-012
    delivered_sha256    bytea,                  -- ADR-010
    integrity_ok        boolean,                -- shown on each delivered file (JS-8)
    removal_state       text,                   -- null | 'pending' | 'removed' | 'removal_failed' (ADR-012)
    completed_at        timestamptz,
    updated_at          timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT ux_tasks_pair UNIQUE (job_id, file_id, destination_id)   -- idempotent Creator AF (ADR-007)
);
CREATE INDEX ix_tasks_job ON tasks (job_id);
CREATE INDEX ix_tasks_file ON tasks (file_id);
CREATE INDEX ix_tasks_pending_unsent ON tasks (updated_at) WHERE status = 'pending' AND sent_at IS NULL;
CREATE INDEX ix_tasks_expired_lease ON tasks (lease_until) WHERE status = 'in_progress';

CREATE TABLE removals (                         -- ADR-012: one row per copy to remove
    id              uuid PRIMARY KEY,
    file_id         uuid NOT NULL REFERENCES files(id),
    task_id         uuid REFERENCES tasks(id),  -- null = the staged blob
    status          text NOT NULL,              -- 'pending' | 'removed' | 'removal_failed'
    attempts        int NOT NULL DEFAULT 0,
    last_error      text,
    sent_at         timestamptz,
    updated_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ix_removals_unsent ON removals (updated_at) WHERE status = 'pending' AND sent_at IS NULL;

CREATE TABLE download_audit (                   -- ADR-015: every issued download URL
    id          bigserial PRIMARY KEY,
    user_id     uuid NOT NULL,
    job_id      uuid NOT NULL,
    file_id     uuid NOT NULL,
    issued_at   timestamptz NOT NULL DEFAULT now()
);
```

The aggregate job status is **derived, not stored** (ADR-009):

```sql
SELECT CASE
         WHEN j.failure_reason IS NOT NULL                            THEN 'failed'
         WHEN j.tasks_created_at IS NULL
           OR count(*) FILTER (WHERE t.status NOT IN ('completed','failed')) > 0 THEN 'in_progress'
         WHEN count(*) FILTER (WHERE t.status = 'failed') = 0          THEN 'completed'
         WHEN count(*) FILTER (WHERE t.status = 'completed') = 0       THEN 'failed'
         ELSE 'completed_with_failures'
       END AS aggregate_status
FROM jobs j LEFT JOIN tasks t ON t.job_id = j.id
WHERE j.id = @jobId
GROUP BY j.id;
```

### 3.3 DMS DB (DMS Service) (new)

The DMS owns teams, membership, binders, folders and documents. It has no `users` table: `user_id`, `uploaded_by` and `deleted_by` are IDs of Auth Service users, without a foreign key, because no service reads another service's database (ADR-001).

```sql
CREATE TABLE teams (
    id                  uuid PRIMARY KEY,
    name                text NOT NULL,
    region              text NOT NULL,                  -- region of the team's documents; source of tasks.region
    docbridge_enabled   boolean NOT NULL DEFAULT false, -- rollout flag (§7.5)
    created_at          timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE team_members (                             -- the entire authorization model of Release 1 (S4)
    team_id     uuid NOT NULL REFERENCES teams(id),
    user_id     uuid NOT NULL,                          -- Auth Service user ID
    added_at    timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, user_id)
);
CREATE INDEX ix_team_members_user ON team_members (user_id);

CREATE TABLE binders (id uuid PRIMARY KEY, team_id uuid NOT NULL REFERENCES teams(id), name text NOT NULL);

CREATE TABLE folders (
    id                  uuid PRIMARY KEY,
    binder_id           uuid NOT NULL REFERENCES binders(id),
    parent_folder_id    uuid REFERENCES folders(id),    -- nested folders (Blueprint §2)
    name                text NOT NULL
);

CREATE TABLE documents (
    id              uuid PRIMARY KEY,
    binder_id       uuid NOT NULL REFERENCES binders(id),
    folder_id       uuid REFERENCES folders(id),
    file_name       text NOT NULL,
    content_type    text NOT NULL,
    size_bytes      bigint NOT NULL,
    sha256          bytea NOT NULL,             -- computed by the DMS while receiving, equal to the declared checksum
    blob_name       text NOT NULL,
    uploaded_by     uuid NOT NULL,              -- the real submitter, never a technical account (ADR-016)
    task_id         uuid UNIQUE,                -- DocBridge task ID: a repeated delivery returns the same document
    created_at      timestamptz NOT NULL DEFAULT now(),
    deleted_at      timestamptz,
    deleted_by      uuid
);

CREATE TABLE outbox_document_deleted (          -- reliable delete callback to DocBridge (ADR-012)
    id              bigserial PRIMARY KEY,
    document_id     uuid NOT NULL,
    deleted_by      uuid NOT NULL,
    created_at      timestamptz NOT NULL DEFAULT now(),
    delivered_at    timestamptz,
    attempts        int NOT NULL DEFAULT 0
);
```

---

## 4. API contracts

All public routes are under API Management. "JWT" means a user access token, validated by APIM (`validate-jwt`) and again by the service (ADR-005). "Service" means a client-credentials token from Auth Service with the scope shown. Error bodies follow RFC 9457 (`application/problem+json`).

### 4.1 Auth Service

The only component that handles passwords.

| Method & path | Auth | Purpose |
|---|---|---|
| `POST /auth/v1/login` | Anonymous, rate limit per IP | `{ email, password }` → `{ accessToken, expiresIn }` + `Set-Cookie: rt=…` |
| `POST /auth/v1/token/refresh` | Refresh cookie | Rotates the refresh token, returns a new access token |
| `POST /auth/v1/logout` | Refresh cookie | Revokes the refresh token family |
| `PUT /auth/v1/me/password` | JWT | `{ currentPassword, newPassword }` → `204`. Revokes the user's sessions |
| `GET /auth/v1/admin/users?search=&page=&limit=` | JWT, `role=admin` | `[{ id, email, name, isAdmin, isDisabled, createdAt }]` |
| `POST /auth/v1/admin/users` | JWT, `role=admin` | `{ email, name, password, teamIds[] }` → `201 { id }`. Creates the user together with their teams (step 7) |
| `PATCH /auth/v1/admin/users/{userId}` | JWT, `role=admin` | `{ name?, isDisabled? }`. Disabling revokes the user's sessions |
| `PUT /auth/v1/admin/users/{userId}/password` | JWT, `role=admin` | Sets a new password for a user who forgot theirs. Revokes the user's sessions |
| `POST /auth/v1/token` | Client credentials (internal) | Service token, 60 min, scopes from `service_clients` |
| `GET /auth/.well-known/jwks.json` | Public | Public signing keys for APIM and the services |

Access token claims: `sub` (user ID, the same in every service), `role` (`user` or `admin`), `iss`, `aud` (DocBridge API and DMS Service; each service checks that it is listed), `exp` (15 min). Membership is never put in the token: it is read from the DMS. Service tokens carry `scope` instead of `role`.

### 4.2 DocBridge API

| Method & path | Auth | Purpose | Story |
|---|---|---|---|
| `POST /api/v1/jobs` | JWT, optional `Idempotency-Key` | Submit a batch → `201 { jobId, taskCount, uploads: [{ fileId, uploadUrl, expiresAt }] }`. A repeated key returns `200` with the existing job | US-2, JS-2, JS-3 |
| `GET /api/v1/jobs?scope=active\|past&page=&limit=` | JWT | Jobs visible to the user → `[{ jobId, createdAt, taskCount, counts, aggregateStatus }]` | US-3, JS-6 |
| `GET /api/v1/jobs/{jobId}` | JWT | Job with `counts` and `aggregateStatus`. `404` if not visible | US-3, JS-4 |
| `GET /api/v1/jobs/{jobId}/tasks?status=&page=&limit=100` | JWT | One page of tasks: file, destination, status, failure reason, integrity, removal state. Same visibility as the job | US-3, JS-4, JS-5, JS-8 |
| `POST /api/v1/files/{fileId}/upload-url` | JWT (submitter only, else 404) | New upload SAS for a file still awaiting upload → `{ uploadUrl, expiresAt }` | ADR-008 |
| `POST /api/v1/files/{fileId}/download-url` | JWT | `{ url, expiresIn: 120 }`; 404 if no access. POST, because each call issues a new short-lived credential | US-4, JS-7 |
| `DELETE /api/v1/files/{fileId}` | JWT (submitter only, else 404) | Delete the file everywhere → `202` | US-5 |
| `POST /api/v1/realtime/negotiate` | JWT | SignalR URL and access token bound to the user | ADR-013 |
| `POST /api/v1/realtime/subscriptions` | JWT | `{ connectionId, jobIds[] }`: adds the connection to the groups of allowed jobs | ADR-013 |
| `POST /api/v1/internal/dms-events/document-deleted` | Service, `events:document-deleted` | `{ documentId, deletedByUserId }` → `202` | ADR-012 |

"Files" here are staged files of a job. A delivered file is a document and belongs to the DMS (Blueprint §2). DocBridge API has no routes for teams, binders and folders: the browser reads them from the DMS (§4.3).

Submission request (`POST /api/v1/jobs`):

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

The client has no file IDs yet, so it refers to a file by its index in `files`. `uploads` comes back in the same order as `files`.

Validation (all or nothing, `400` with a per-item problem list): 1 to 100 files, 1 to 20 distinct destinations, at most 2,000 pairs, type in PDF/DOCX/XLSX/PNG/JPG by declared MIME type and extension, size from 1 byte to 1 GB, SHA-256 is 64 hex characters, every file mapped at least once. Then one `POST /dms/v1/destinations/check` for all destinations: if any of them is not allowed, the whole submission is rejected with `403` that names them (ADR-008, JS-1, JS-2).

### 4.3 DMS Service (new)

The DMS Service has two APIs with different callers:

- **Service API** (`/dms/v1/*`): the four browsing routes are published on API Management and called by the browser with the user's JWT (US-1). The other routes are called only by our own backend (DocBridge API, the workers, Auth Service) and are not published.
- **Admin API** (`/dms/admin/v1/*`): called by the `/admin` section of the SPA, through API Management, by a user with `role=admin`. It is how teams, binders and folders get into the DMS at all, since in Release 1 the DMS has no other UI (S1).

#### Service API

Routes for a request of a signed-in user. They take the user's JWT, and the DMS checks the membership of its `sub`:

| Method & path | Caller | Response |
|---|---|---|
| `GET /dms/v1/teams?docbridgeEnabled=true` | Browser; DocBridge API for the job list and downloads | Teams the user belongs to: `[{ id, name, region }]`. Without the filter: all their teams |
| `GET /dms/v1/teams/{teamId}/binders` | Browser | `[{ id, name }]`; `403` if not a member |
| `GET /dms/v1/binders/{binderId}/items` | Browser | One level: `{ folders: […], documents: […] }`; `403` if not a member |
| `GET /dms/v1/folders/{folderId}/items` | Browser | One level inside a folder: `{ folders: […], documents: […] }`; `403` if not a member |
| `POST /dms/v1/destinations/check` **(new)** | DocBridge API, with the user's JWT forwarded | `{ destinations: [{ teamId, binderId, folderId? }] }` → per destination `{ allowed, region, teamName, binderName, folderPath }`. Allowed when the user is a member, the team has DocBridge enabled, the binder belongs to the team and the folder to the binder. One call per submission |

Routes for work without a user, called with a service token:

| Method & path | Scope | Request and response |
|---|---|---|
| `POST /dms/v1/documents` | `documents:ingest` | Multipart: metadata `{ taskId, binderId, folderId?, name, contentType, checksumSha256, onBehalfOf }`, then the file bytes. `201 { documentId }`; `200` with the existing document if `taskId` was already ingested; `403` if the `onBehalfOf` user is not a member of the binder's team at that moment; `404` if the destination does not exist; `422` if the received bytes do not match `checksumSha256` |
| `DELETE /dms/v1/documents/{documentId}` | `documents:delete` | Removes a delivered copy (ADR-012). Only documents delivered by DocBridge (`task_id` is set). Membership is not checked: the submitter may have left the team since |
| `PUT /dms/v1/users/{userId}/teams` **(new)** | `memberships:write` | `{ teamIds[] }` → `204`. Adds the memberships of a user being created, all or none; safe to repeat; `422` for an unknown team |

The integrity chain is: the browser declares the checksum → Imp. AF verifies the staged file → Delivery AF hashes the stream → the DMS verifies what it received before it stores the document (ADR-010).

#### Admin API (admin UI → DMS)

All routes require a user JWT with `role=admin`, checked by API Management and again by the DMS Service. They back the admin screens of steps 31 and 32. Users themselves are managed in Auth Service (§4.1).

| Method & path | Purpose | Admin screen |
|---|---|---|
| `GET /dms/admin/v1/teams` | List teams with region and `docbridgeEnabled` | Teams |
| `POST /dms/admin/v1/teams` | Create a team `{ name, region }` | Teams |
| `PATCH /dms/admin/v1/teams/{teamId}` | Rename a team or turn DocBridge on or off `{ name?, docbridgeEnabled? }` | Teams |
| `GET /dms/admin/v1/teams/{teamId}/members` | User IDs of the members and when they were added | Team members |
| `PUT /dms/admin/v1/teams/{teamId}/members/{userId}` | Add a member | Team members |
| `DELETE /dms/admin/v1/teams/{teamId}/members/{userId}` | Remove a member; read-only views catch up after the 60 s cache (ADR-016) | Team members |
| `GET /dms/admin/v1/teams/{teamId}/binders` | Binders of a team | Binders |
| `POST /dms/admin/v1/teams/{teamId}/binders` | Create a binder `{ name }` | Binders |
| `PATCH /dms/admin/v1/binders/{binderId}` | Rename a binder | Binders |
| `GET /dms/admin/v1/binders/{binderId}/folders?parentId=` | One level of folders | Folders |
| `POST /dms/admin/v1/binders/{binderId}/folders` | Create a folder `{ name, parentFolderId? }` | Folders |
| `PATCH /dms/admin/v1/folders/{folderId}` | Rename a folder | Folders |
| `GET /dms/admin/v1/binders/{binderId}/documents?folderId=&cursor=` | Documents in a binder or folder, with the uploader's user ID and whether they came from DocBridge | Documents |
| `DELETE /dms/admin/v1/documents/{documentId}` | Delete a document. If DocBridge delivered it, the DMS writes the outbox row and calls DocBridge's `document-deleted` route (step 6, ADR-012) | Documents |

The DMS stores only user IDs, so the admin UI takes names and emails from `GET /auth/v1/admin/users`.

**(new)** Deleting users, teams, binders and folders is out of scope for Release 1: users can only be disabled, the rest only renamed, so jobs and tasks never point to a destination that silently disappeared.

---

## 5. Release 1: Core

Release 1 delivers US-1 to US-5 in one region, with Auth Service and the DMS Service built by us (S1). The scope: users created by an administrator, login and sessions; a destination browser filtered by real team membership; multi-file selection with direct upload to staging and per-file progress; mapping files to destinations and submitting the batch in one action with instant acknowledgement; asynchronous, independent delivery of each task with automatic retries; tracking of jobs and tasks down to each failure reason; downloading a file directly from staging, scoped to the team; deleting a file everywhere; staging encrypted at rest with 30-day retention after completion.

### Foundation

**1 - Solution skeleton and local environment (3 days)**
- Create the solution layout of §2 with .NET 10 projects, shared `Directory.Build.props`, nullable and warnings-as-errors.
- `docker-compose.yml`: PostgreSQL 16 (three databases), Azurite, Service Bus emulator with a config file for the four queues and their dead-letter settings (`MaxDeliveryCount = 10`, ADR-014), Azure SignalR local emulator (serverless mode), the Functions host, the three services and the Vite dev server. Connection strings come from `.env`; locally there is no Managed Identity (ADR-002).
- **(new)** `tools/blob-event-relay`: Azurite does not emit Event Grid events, so a dev-only worker lists new blobs in the local `staging` container and posts a `BlobCreated`-shaped message to `upload-events`. It never ships to the cloud.
- GitHub Actions `ci.yml`: restore, build, `dotnet test`, `npm ci && npm test && npm run build` on every PR.
- Decision: [ADR-002](./ADR/ADR-002-cloud-platform.md), [ADR-003](./ADR/ADR-003-worker-compute.md), [ADR-020](./ADR/ADR-020-infrastructure-as-code-and-ci-cd.md)

**2 - Infrastructure as code (5 days)**
- `modules/control-plane.bicep`: API Management, Container Apps environment (VNet-integrated, internal ingress for Auth Service, DocBridge API and DMS Service), PostgreSQL Flexible Server with a customer-managed key **set at creation**, three databases and their Entra roles, the `citext` extension allow-listed, Service Bus namespace with `jobs`, SignalR Service, Static Web Apps (Standard), Application Insights, Container Registry.
- `modules/data-plane.bicep`, parameterized by region and deployed from a list that holds one region in Release 1 (S3): staging storage account (CMK, CORS `PUT` from the SPA origin only), `dms-documents` storage account **(new)**, Event Grid system topic and subscription (`BlobCreated` → `upload-events`), `upload-events`, `tasks` and `removals` queues, Function app (Flex Consumption) with VNet integration, regional key vault.
- `modules/keyvault.bicep`, `modules/identities.bicep`: one user-assigned Managed Identity per service. Each gets only its own secrets and its own data roles (ADR-001), plus wrap/unwrap rights on its CMK (ADR-018). Soft delete and purge protection on; yearly key rotation policy.
- API Management tier: must reach the internal Container Apps ingress and have an SLA ≥ 99.9% (ADR-005). **(new)** We propose Standard v2 with outbound VNet integration.
- Decision: [ADR-004](./ADR/ADR-004-http-services-hosting.md), [ADR-005](./ADR/ADR-005-api-gateway.md), [ADR-017](./ADR/ADR-017-regions-and-data-residency.md), [ADR-018](./ADR/ADR-018-encryption-at-rest.md)

**3 - Deployment pipeline (2 days)**
- `deploy.yml` with the order from ADR-020: build and test → push images to ACR → Bicep `what-if` then deploy → EF Core migration bundles for the three databases → new Container Apps revisions, Function app packages, Static Web Apps.
- OIDC workload identity federation, no Azure secret in GitHub. GitHub environments `dev` (automatic on `main`) and `prod` (manual approval, the only manual step).
- Infrastructure outputs become app settings; secrets are Key Vault references by name.
- Decision: [ADR-020](./ADR/ADR-020-infrastructure-as-code-and-ci-cd.md)

### DMS Service (new, S1)

**4 - DMS data model and service skeleton (2 days)**
- `Dms.Service` project, EF Core model and migration for §3.3, a seed migration for the dev environment (two teams, one of them with DocBridge enabled, binders, nested folders, members with the user IDs seeded in Auth DB).
- JWT validation against Auth Service JWKS; `aud` must include the DMS. Authorization policies: signed-in user, one per scope (`documents:ingest`, `documents:delete`, `memberships:write`), `admin`.
- Runs as a Container App with internal ingress only.

**5 - DMS service API for DocBridge (4 days)**
- Implement the service routes of §4.3. User routes take the acting user from `sub` of the JWT; `POST /documents` takes it from `onBehalfOf`, because the user may be offline by then.
- Permission rule: a member of the binder's team reads and uploads in it (S4). There are no roles.
- `POST /destinations/check` answers all destinations of a submission in one query (`team_members` joined with `teams`, `binders` and `folders`), so the submission stays inside 500 ms. A destination that does not exist and one in another team get the same answer.
- `POST /documents` checks membership, then streams the file part to the `dms-documents` blob while it calculates SHA-256. If the result differs from `checksumSha256`, it deletes the blob and answers `422`; otherwise it writes the `documents` row with `uploaded_by = onBehalfOf`. `task_id` is unique: a second call with the same task ID returns the existing document instead of a duplicate (see §7.1).
- `DELETE /documents/{id}` soft-deletes the row and deletes the blob.
- Decision: [ADR-016](./ADR/ADR-016-dms-identity.md)

**6 - DMS admin API and the document-deleted callback (2.5 days)**
- Admin routes of §4.3 for teams (with region and the DocBridge flag), members, binders, folders and documents (list and delete).
- Deleting a document in the admin API writes `outbox_document_deleted` in the same transaction. A `BackgroundService` in the DMS sends each row to `POST /api/v1/internal/dms-events/document-deleted` with a `dms-service` client-credentials token, retrying with backoff until it gets `202`.
- Decision: [ADR-012](./ADR/ADR-012-file-deletion.md)

### Users, login and sessions

**7 - Auth DB, user administration and login (3 days)**
- EF Core model and migration for §3.1.
- `POST /admin/users`: validate email and password policy (min 12 chars) and at least one team (§2 Assumptions) → insert the user with `activated_at = null` → `PUT /dms/v1/users/{id}/teams` with a `memberships:write` token → set `activated_at`. Users and memberships live in two databases, so there is no common transaction: if the DMS call fails, the answer is an error and the user cannot log in. Repeating the request with the same email continues a user that was never activated; for an activated user it gives `409`.
- Passwords: the administrator sets the first one, and the user can change it (`PUT /me/password`). An administrator sets a new one for a user who forgot theirs. Both revoke all refresh tokens of the user. Every change is written to `auth_audit`. Store `password_hash` with `PasswordHasher<T>`.
- `POST /login`: rejects disabled and not yet activated users; constant-time failure path, generic error message, `auth_audit` entry; account lockout after 10 failures in 15 minutes.
- Decision: [ADR-001](./ADR/ADR-001-microservice-architecture.md), [ADR-016](./ADR/ADR-016-dms-identity.md)

**8 - Tokens: JWT signing, JWKS, refresh rotation, client credentials (3 days)**
- RS256 access tokens, 15 minutes. **The private key never leaves Key Vault**: Auth Service signs through `CryptographyClient.SignDataAsync`; `/jwks.json` publishes the current and previous public key so that a key rotation does not break validation.
- Refresh token: 256-bit random value, 7 days, sent as `rt` cookie with `HttpOnly; Secure; SameSite=Strict; Path=/auth/v1/token`. Each refresh rotates it; reusing a rotated token revokes the whole family (theft detection). The SPA keeps the access token in memory only.
- **(new)** `SameSite=Strict` requires the SPA and the API to share a registrable domain (e.g. `app.<domain>` and `api.<domain>`); the refresh call also requires a custom header, so it always triggers a CORS preflight.
- `POST /auth/v1/token` (client credentials) for `delivery-worker` (`documents:ingest`, `documents:delete`), `auth-service` (`memberships:write`) and `dms-service` (`events:document-deleted`), with secrets in Key Vault and scopes from `service_clients`. DocBridge API needs none: it forwards the user's JWT. Service tokens last 60 minutes and are cached by callers until 5 minutes before expiry.
- Admin bootstrap: the migration bundle seeds the first admin from `Bootstrap__AdminEmail`, without teams; the password is set from a Key Vault secret during the initial credentials setup (ADR-020).
- Decision: [ADR-001](./ADR/ADR-001-microservice-architecture.md), [ADR-005](./ADR/ADR-005-api-gateway.md)

**9 - Gateway policies and routes (2 days)**
- APIM APIs: `/auth/*` → Auth Service, `/api/*` → DocBridge API, `/dms/admin/*` and the four browsing routes of `/dms/v1/*` (teams, binders, items) → DMS Service. The other `/dms/v1/*` routes are **not** published: only internal callers reach them.
- `validate-jwt` on every operation except login, refresh and JWKS, using `openid-config`/JWKS from Auth Service, with the `aud` of the target API; `/dms/admin/*` and `/auth/v1/admin/*` also require `role=admin`; `/api/v1/internal/*` requires the service scope.
- `rate-limit-by-key`: per IP on login (10/min), per `sub` elsewhere (300/min). CORS: only the SPA origin, credentials allowed. Max request body 1 MB (no file bytes pass through, ADR-008).
- Decision: [ADR-005](./ADR/ADR-005-api-gateway.md)

**10 - SPA shell and auth screens (3 days)**
- Vite + React + TypeScript app with routing, an API client that refreshes the access token once on `401` and retries, route guards for `/admin`.
- Login, logout and change-password screens; an empty state for a user who has no team with DocBridge enabled.
- `staticwebapp.config.json` with a Content Security Policy that limits scripts to the SPA origin and `connect-src` to the API, staging storage and SignalR (ADR-019).
- Decision: [ADR-019](./ADR/ADR-019-spa-hosting.md)

### US-1: Browse destinations

**11 - Destination reads through the Gateway (1 day)**
- The browser calls the four browsing routes of the DMS (`/teams?docbridgeEnabled=true`, `/teams/{id}/binders`, `/binders/{id}/items`, `/folders/{id}/items`, built in step 5) through API Management with the user's JWT. DocBridge API is not on this path. The DMS checks membership at every level and answers `403` otherwise.
- In DocBridge API: `IMemoryCache` for 60 s per user for the list of teams, used by the job list, status subscriptions and downloads (ADR-016). Browsing, submission and delivery always read the current membership.
- Target < 1 s for 50 teams: one DMS call for teams, binders loaded on expand.
- Decision: [ADR-016](./ADR/ADR-016-dms-identity.md)

**12 - Destination browser UI (2 days)**
- Tree: team → binder → folders (lazy, one level per expand), with multi-select of destinations. Documents of a level are shown for orientation only and cannot be selected.
- Empty and error states; selected destinations persist in the batch draft.

### US-2: Distribute a batch of documents

**13 - DocBridge DB schema and data access (2 days)**
- EF Core model and migration for §3.2; the `task_status` enum mapped through Npgsql.
- `TaskStateMachine` in `DocBridge.Core` encodes the transition table of ADR-009; every status write goes through it, so an invalid transition throws in tests.
- Decision: [ADR-006](./ADR/ADR-006-service-storage.md), [ADR-009](./ADR/ADR-009-task-lifecycle.md)

**14 - Submission endpoint (4.5 days)**
- `POST /api/v1/jobs`: validation of §4.2 → one `POST /dms/v1/destinations/check` with the user's JWT → insert **one** `jobs` row (server-generated file IDs inside `submission`, together with the region and the names of team, binder and folder returned by the check) → send `{ jobId }` to `jobs` → set `queued_at` → build one SAS per file → `201`.
- `Idempotency-Key`: a second request with the same key from the same user hits `ux_jobs_idempotency` and returns `200` with the existing job and fresh upload URLs, so a retry after a timeout does not create a second batch.
- If the send fails, the request still returns `201`: the job is stored and Timer AF re-sends it after 2 minutes (ADR-007).
- SAS: user delegation key from the API's Managed Identity, cached for 1 hour, so signing 100 URLs is local CPU work and fits the 500 ms p99 budget.
- `POST /files/{fileId}/upload-url` finds the job by `file_ids` and returns a fresh SAS for the submitter while the file is awaiting upload and the deadline has not passed; otherwise `409` or `404`.
- Decision: [ADR-007](./ADR/ADR-007-asynchronous-delivery.md), [ADR-008](./ADR/ADR-008-direct-upload-submit-first.md)

```csharp
// SAS for one file: create + write on exactly one blob, HTTPS only, expires shortly after the deadline (ADR-008, S6)
UserDelegationKey key = await _delegationKeys.GetAsync(ct);          // cached, refreshed hourly
var sas = new BlobSasBuilder
{
    BlobContainerName = "staging",
    BlobName          = $"{job.Id}/{file.Id}",
    Resource          = "b",
    StartsOn          = now.AddMinutes(-5),                           // clock skew
    ExpiresOn         = job.UploadDeadline.AddMinutes(15),
    Protocol          = SasProtocol.Https,
};
sas.SetPermissions(BlobSasPermissions.Create | BlobSasPermissions.Write);
Uri uploadUrl = new BlobUriBuilder(_staging.GetBlobClient(sas.BlobName).Uri)
{
    Sas = sas.ToSasQueryParameters(key, _staging.AccountName)
}.ToUri();
```

**15 - File selection, hashing and mapping UI (4 days)**
- File picker and drag-and-drop; client-side checks for type, size ≤ 1 GB, at most 100 files and 2,000 pairs.
- SHA-256 per file in a Web Worker with `hash-wasm`, read in 8 MB chunks, with a progress bar per file; the UI thread never blocks (JS-2).
- Mapping matrix (files × destinations) with "assign to all" shortcuts. Submit is enabled only when every file is mapped and every hash is ready.
- Decision: [ADR-010](./ADR/ADR-010-file-integrity.md)

**16 - Direct upload with progress and resume (3 days)**
- After `201`, upload each file with `BlockBlobClient.uploadData` (8 MB blocks, 4 files in parallel), showing per-file progress.
- On a `403` (expired SAS) or after reopening the job, request a fresh URL (step 14) and upload again; the server's blob name makes a re-upload overwrite the same blob before verification.
- A `beforeunload` warning while uploads are running (ADR-008 accepts that the tab must stay open).
- Decision: [ADR-008](./ADR/ADR-008-direct-upload-submit-first.md)

**17 - Creator AF (2 days)**
- Trigger: `jobs` queue. Under the job row lock: upsert the file rows from `submission`, insert all tasks as `awaiting_upload` (`ON CONFLICT (job_id, file_id, destination_id) DO NOTHING`), move the tasks of already verified files to `pending`, set `tasks_created_at`; commit. Then send the Tasks messages, set `sent_at`, and publish the statuses to SignalR.
- A repeated Jobs message finds `tasks_created_at` set and only re-sends unsent pending tasks.
- Decision: [ADR-007](./ADR/ADR-007-asynchronous-delivery.md), [ADR-009](./ADR/ADR-009-task-lifecycle.md)

**18 - Upload verification: Event Grid → Imp. AF (4 days)**
- Trigger: `upload-events`. Parse the blob name into job and file IDs; ignore unknown names.
- **Outside the lock**: read the blob properties and stream the content once, checking the size, the type by content (magic bytes: `%PDF-`; PNG signature; JPEG `FF D8 FF`; DOCX/XLSX = ZIP with `word/` or `xl/` entries) and the SHA-256.
- Rules, in order: the file is deleted → delete the blob (ADR-012); the blob was committed after the deadline → delete the blob and let Timer AF fail the tasks (ADR-011); the file is already verified with the same ETag → duplicate event, complete the message; the file is verified with a **different** ETag → fail its unfinished tasks with "file changed after verification" (ADR-010).
- **Under the job row lock**: upsert the file as verified (or failed with "file failed verification: <reason>"), record `blob_etag` and `blob_committed_at`, move its `awaiting_upload` tasks to `pending` (or `failed`); commit; send, set `sent_at`, publish.
- Decision: [ADR-009](./ADR/ADR-009-task-lifecycle.md), [ADR-010](./ADR/ADR-010-file-integrity.md), [ADR-011](./ADR/ADR-011-scheduled-work.md)

```csharp
// Imp. AF: the race with Creator AF is solved by the job row lock (ADR-009).
// If Creator AF has not run yet, the UPDATE matches no tasks; Creator AF will move them when it runs.
await using var tx = await db.Database.BeginTransactionAsync(ct);
await db.Database.ExecuteSqlInterpolatedAsync($"SELECT 1 FROM jobs WHERE id = {jobId} FOR UPDATE", ct);
await files.UpsertVerifiedAsync(jobId, fileId, check.ETag, check.CommittedAt, ct);
List<Guid> ready = await db.Database.SqlQuery<Guid>($"""
    UPDATE tasks SET status = 'pending', updated_at = now()
    WHERE file_id = {fileId} AND status = 'awaiting_upload'
    RETURNING id AS "Value"
    """).ToListAsync(ct);
await tx.CommitAsync(ct);

await tasksQueue.SendAsync(ready, ct);   // after commit; Timer AF re-sends if we crash here
await tasks.MarkSentAsync(ready, ct);
await realtime.PublishAsync(jobId, ready, TaskStatus.Pending, ct);
```

**19 - Delivery AF: claim, stream, verify, record (4 days)**
- Trigger: `tasks`. Claim with a conditional update and a lease (§7.1); a task that is not claimable is skipped and the message completed (ADR-007).
- Read the blob with `If-Match: <blob_etag>`; a `412` fails the task with "file changed after verification" (ADR-010).
- Stream to `POST /dms/v1/documents` with the `delivery-worker` token, `onBehalfOf = submitter_user_id`, `taskId` and the submitted SHA-256, hashing while streaming. The DMS compares the hash of the received bytes before it stores the document; on `422` fail the task with "checksum mismatch at delivery". Nothing has to be removed, because nothing was stored.
- A `BackgroundService`-style heartbeat extends `lease_until` every 2 minutes while streaming **(new)**.
- Before marking `completed`, re-check `files.deleted_at`; if the file was deleted meanwhile, remove the delivered document and fail with "file deleted" (ADR-012).
- On completion: `status = completed`, `dms_document_id`, `delivered_sha256`, `integrity_ok = true`; then the job completion check (§7.1) and a SignalR publish.
- Decision: [ADR-007](./ADR/ADR-007-asynchronous-delivery.md), [ADR-010](./ADR/ADR-010-file-integrity.md), [ADR-012](./ADR/ADR-012-file-deletion.md), [ADR-016](./ADR/ADR-016-dms-identity.md)

```sql
-- Claim (ADR-007), with a lease so a crashed worker does not leave the task in progress forever (§7.1)
UPDATE tasks
SET    status = 'in_progress', attempts = attempts + 1,
       lease_until = now() + interval '10 minutes', updated_at = now()
WHERE  id = @taskId
  AND (status = 'pending' OR (status = 'in_progress' AND lease_until < now()))
RETURNING job_id, file_id, destination_id, attempts;
```

**20 - Delivery AF: failure classification, retries, throughput cap (3 days)**
- `FailureClassifier` in `DocBridge.Core` (ADR-014); unknown errors are transient.
- Transient with `attempts < 4`: back to `pending`, store `last_error`, schedule a new Tasks message after 1, 5 or 15 minutes (`ScheduledEnqueueTimeUtc`), complete the original. Transient with `attempts = 4`: `failed` with "retries exhausted: <last error>".
- Throughput cap to protect the DMS (ADR-007): `maximumInstanceCount = 10` on the Function app and `maxConcurrentCalls = 4` in `host.json`, so at most 40 deliveries run at once. At ~20 s per delivery, a 2,000-task batch finishes in about 17 minutes; both values are configuration.
- Decision: [ADR-014](./ADR/ADR-014-retry-and-dead-letter.md)

```csharp
public static Failure Classify(Exception ex) => ex switch
{
    DmsException { Status: 404 }                    => Failure.Permanent("destination not found"),
    DmsException { Status: 403 }                    => Failure.Permanent("permission denied"),
    DmsException { Status: 429 or >= 500 }          => Failure.Transient(ex.Message),
    RequestFailedException { Status: 412 }          => Failure.Permanent("file changed after verification"),
    DmsException { Status: 422 }                    => Failure.Permanent("checksum mismatch at delivery"),
    FileDeletedException                            => Failure.Permanent("file deleted"),
    HttpRequestException or TimeoutException
        or TaskCanceledException                    => Failure.Transient(ex.Message),
    _                                               => Failure.Transient(ex.Message),   // unknown → transient (ADR-014)
};
```

**21 - Timer AF (3 days)**
- Every 5 minutes, single instance, each sweep in batches of 500 and idempotent (ADR-011):
  1. **Deadline**: jobs past `upload_deadline` with tasks still `awaiting_upload` → under the job row lock fail them with "file was not uploaded".
  2. **Re-queue**: jobs with `queued_at IS NULL`, pending tasks with `sent_at IS NULL` and removals with `sent_at IS NULL`, all older than 2 minutes → send again.
  3. **(new) Expired leases**: `in_progress` tasks with `lease_until < now()` → back to `pending` and re-sent; when `attempts = 4` → `failed` with "retries exhausted: worker stopped".
  4. **(new) Job completion safety net**: set `completed_at` on jobs whose tasks are all final but `completed_at` is null (see §7.1).
  5. **Retention**: jobs completed more than 30 days ago with `staging_purged_at IS NULL` → delete their staged blobs, set `staging_deleted_at` and `staging_purged_at`.
- Every status it changes is published to SignalR (ADR-013).
- Decision: [ADR-011](./ADR/ADR-011-scheduled-work.md)

**22 - Dead-letter AF and alert (2 days)**
- One function per dead-letter queue (`jobs`, `upload-events`, `tasks`, `removals`), each writing a final status (ADR-014): task → `failed` "processing error: <DLQ reason>"; job → `jobs.failure_reason`; upload event → the file's tasks fail with "file could not be verified"; removal → `removal_failed`.
- Azure Monitor alert: dead-letter message count > 0 on any queue, for 5 minutes.
- Decision: [ADR-014](./ADR/ADR-014-retry-and-dead-letter.md)

### US-3: Track deliveries

**23 - Job read API (3 days)**
- `GET /jobs`: visible jobs = `submitter_user_id = sub` or `destination_team_ids && <the user's teams>` (GIN overlap; teams from the 60 s cache) (JS-6). `scope=active` = `completed_at IS NULL`; `past` = completed. `page` / `limit`, ordered by `submitted_at DESC, id`. Counts per status come from one aggregate query for the whole page.
- `GET /jobs/{id}`: job, counts and aggregate status (§3.2). `GET /jobs/{id}/tasks`: tasks by page (up to 100), filtered by status, with file name, destination path (from the names stored in `submission`), status, failure reason, integrity result and removal state. 2,000 tasks are never sent in one response. Both give `404` if the job is not visible.
- Decision: [ADR-009](./ADR/ADR-009-task-lifecycle.md), [ADR-016](./ADR/ADR-016-dms-identity.md)

**24 - Real-time statuses through SignalR (3 days)**
- `POST /realtime/negotiate` returns the SignalR URL and a token with `userId = sub`. `POST /realtime/subscriptions` runs the same visibility check as `GET /jobs/{id}` for each job and adds the connection to group `job-{id}` with the SignalR Management SDK.
- Publishers: the SignalR output binding in all Functions; the Management SDK in DocBridge API for deletions. Message: `{ jobId, taskId, status, failureReason, integrityOk, removalState }`, never file content.
- Publishing is best effort and happens after the commit; a failed publish is logged and does not fail the work (ADR-013).
- Decision: [ADR-013](./ADR/ADR-013-real-time-status.md)

**25 - Jobs list and job detail UI (3 days)**
- Active and past job lists with aggregate status and counts; job detail with one row per file × destination (status, reason, integrity badge, removal state).
- A SignalR connection with automatic reconnect; **after every connect or reconnect, reload the job from the API** (ADR-013). A message updates the task if it is on the open page; counts and aggregate status are re-read from `GET /jobs/{id}`, at most once every 2 seconds **(new)**, because the client no longer holds all tasks.

### US-4: Retrieve a file

**26 - Download URL endpoint (2 days)**
- `POST /files/{fileId}/download-url`: the user is a member of at least one team the file was sent to (`tasks.team_id` of the file against the user's teams), even if it was also sent to other teams (ADR-015, S5). The same rule applies to the submitter. Otherwise, or when the file is deleted or purged, `404` with the same body.
- Read SAS for one blob, 120 seconds, HTTPS only, with `Content-Disposition: attachment; filename*=UTF-8''<original name>`. Insert into `download_audit`.
- Decision: [ADR-015](./ADR/ADR-015-direct-download.md)

**27 - Download UI (0.5 days)**
- A download button per file in the job detail; it requests the URL and opens it. A `404` shows "file is no longer available".

### US-5: Delete a file

**28 - Deletion routes and "mark first" (2 days)**
- `DELETE /files/{fileId}`: only the submitter (`jobs.submitter_user_id = sub`), otherwise `404`.
- `POST /internal/dms-events/document-deleted`: find the task by `dms_document_id`. If the deleting user is the submitter, delete the file everywhere; otherwise mark only that task's copy `removed` (ADR-012).
- "Delete everywhere", under the job row lock: upsert the file with `deleted_at`, fail its `awaiting_upload` and `pending` tasks with "file deleted", insert one `removals` row for the staged blob and one per completed task (`removal_state = 'pending'`); commit; send the removal messages; publish; answer `202`.
- Decision: [ADR-012](./ADR/ADR-012-file-deletion.md)

**29 - Removal handler, tasks in flight, late uploads (2 days)**
- The `removals` trigger lives in the Delivery AF app (ADR-012): delete the staged blob, or `DELETE /dms/v1/documents/{id}` with the `documents:delete` scope. A `404` from either counts as success. Same classification and backoff as deliveries; exhausted → `removal_failed`.
- In-flight deliveries and late uploads are handled in steps 18 and 19.
- Decision: [ADR-012](./ADR/ADR-012-file-deletion.md)

**30 - Delete UI and removal state (1 day)**
- A delete action, shown only to the submitter, with a confirmation dialog; the removal state of each copy is shown in the job detail.

### Admin (new, S1)

**31 - Admin UI: users, teams, membership, DocBridge flag (3 days)**
- `/admin` section of the SPA, visible only with `role=admin`. Screens: users (create with teams and a first password, disable, set a new password), teams with the DocBridge flag (the rollout flag, §7.5), team members. Names and emails come from Auth Service, membership from the DMS.

**32 - Admin UI: binders, folders, documents (2 days)**
- Binder and nested folder management; a document list per binder with delete. Deleting a document delivered by DocBridge triggers the callback of step 6.

### Operations and launch

**33 - Observability and alerts (2 days)**
- Azure Monitor OpenTelemetry distro in every service and Function app; custom metrics `docbridge.submit.duration`, `docbridge.task.completed`, `docbridge.task.failed{reason}`, `docbridge.delivery.duration`.
- Workbook: submissions, deliveries per hour, failure rate, p99 submit latency, queue lengths, DLQ counts.
- Alerts in §7.5. Structured logging with correlation IDs across queues is a Release 2 item.

**34 - Integration test harness (2 days)**
- Shared xUnit fixtures with Testcontainers (PostgreSQL, Azurite, Service Bus emulator) and an in-process DMS fake for worker tests; a CI job that runs the integration suite.

**35 - Pilot launch (1 day)**
- Production deployment, smoke checks, enabling the pilot team, a review of metrics against the DoD (§7.5).

### Release 1 total

| Area | Steps | Days |
|---|---|---|
| Foundation | 1–3 | 10 |
| DMS Service | 4–6 | 8.5 |
| Users, login and sessions | 7–10 | 11 |
| US-1 Browse destinations | 11–12 | 3 |
| US-2 Distribute a batch | 13–22 | 31.5 |
| US-3 Track deliveries | 23–25 | 9 |
| US-4 Retrieve a file | 26–27 | 2.5 |
| US-5 Delete a file | 28–30 | 5 |
| Admin UI | 31–32 | 5 |
| Operations and launch | 33–35 | 5 |
| **Release 1** | **35 steps** | **90.5 days** |

One engineer, no contingency included: about 18–19 working weeks.

---

## 6. Release 2

An outline with rough estimates; each item gets a full walkthrough after Release 1 ships. "Needs ADR" marks a real architectural choice that is not decided yet.

| # | Feature | Approach | Estimate | Needs ADR |
|---|---|---|---|---|
| R2-1 | Multi-region routing per destination | Deploy the second data plane (EU) and a second DMS instance; Creator AF puts each task on the Tasks queue of its destination's region; one upload URL per region a file goes to; Imp. AF verifies per copy; download from a copy in the user's region; retention and deletion remove every copy. Applies the consequences listed in ADR-017 | 12 days | No (ADR-017), but the client must confirm residency |
| R2-2 | Job cancellation | Cancel unfinished tasks of a job under the job row lock with "job cancelled"; in-flight deliveries check the job state before completing (like deletion). Open: keep or remove already delivered copies | 3 days | Yes: interaction with deletion and delivered copies |
| R2-3 | Re-run failed tasks in one action | Reset failed tasks whose file is still in staging back to `pending` with a new attempt counter; reject when the file was deleted or purged | 3 days | Yes: reuse the task row vs. create a new task (audit history) |
| R2-4 | Richer delivery reporting | Per-destination summaries; CSV export of a job with statuses, reasons and checksums (audit evidence for JS-8); async export for large jobs | 5 days | No |
| R2-5 | Edge throttling per client organization | `rate-limit-by-key` and quotas in APIM keyed by an organization claim in the JWT | 3 days | Yes: what an organization is (no such concept in the Blueprint yet) |
| R2-6 | Structured logging with correlation IDs | W3C `traceparent` carried through Service Bus application properties; one trace from submission to every delivery; log schema and retention | 4 days | No |
| R2-7 | Advanced per-binder RBAC | Binder-level grants on top of team membership; DMS schema, admin UI, cache invalidation | 6 days | Yes: permission model and its evaluation in the DMS |
| R2-8 | E2E and load tests (moved from Release 1, S7) | Playwright for US-1..US-5; k6 / Azure Load Testing for 500 ms p99, 2,000-task batch, 90,000 deliveries/day, 200 concurrent users | 8 days | No |
| | **Release 2 (rough)** | | **44 days** | |

---

## 7. Don't focus on the happy path only

### 7.1 Concurrency

| Situation | What happens | Source |
|---|---|---|
| Creator AF and Imp. AF run for the same job at the same time | Both lock the job row (`SELECT … FOR UPDATE`); whichever runs second moves the task to `pending`. The tasks are queued exactly once | ADR-009 |
| 100 files of one job are verified at once | Imp. AF reads and hashes **before** taking the lock; the locked transaction is a few short statements, so waiting on the row stays in milliseconds | ADR-009 |
| The same Jobs / Tasks / upload message arrives twice | Creator AF: unique `(job_id, file_id, destination_id)` + `ON CONFLICT DO NOTHING`. Delivery AF: conditional claim. Imp. AF: same-ETag events are ignored | ADR-007 |
| Two Delivery AF instances get the same task | Only one claim `UPDATE` returns a row; the other completes its message and stops | ADR-007 |
| **(new)** A worker crashes after claiming a task | Without a lease the task stays `in_progress` forever, because the redelivered message cannot claim it. The claim sets `lease_until`, the heartbeat extends it, and both a redelivered message and Timer AF can take over an expired lease | Gap in ADR-007 / ADR-009, closed here |
| **(new)** A worker crashes after the DMS stored the document but before `completed` | The retry sends the same `taskId`; the DMS returns the existing document instead of a duplicate | Possible because we own the DMS (S1) |
| Two last tasks of a job finish at the same moment | Each worker checks "all tasks final → set `completed_at`" **after** its own commit, so the later one always sees both; Timer AF is the safety net if both crash | ADR-011, step 21 |
| A file is deleted while it is being delivered | Delivery AF re-checks `files.deleted_at` before `completed`, removes the copy it just delivered and fails the task with "file deleted" | ADR-012 |
| A client overwrites a blob after verification | Delivery AF reads with `If-Match` on the recorded ETag → `412` → "file changed after verification" | ADR-010 |
| The deadline passes while Imp. AF is processing an upload | The blob's commit time decides, not the processing time | ADR-011 |
| A user leaves the team between submission and delivery | The DMS checks membership again on delivery → `403` → permanent "permission denied" | ADR-016 |
| **(new)** The DMS is down while an administrator creates a user | The user stays not activated and cannot log in; repeating the request adds the teams and activates them | Step 7 |

### 7.2 Failure modes

| Dependency down | Effect | Handling | Recovery |
|---|---|---|---|
| DMS Service | Browsing, submission and creating users fail (`503`); deliveries fail with transient errors | Submissions are rejected cleanly, nothing is stored; deliveries back off 1/5/15 min | Up to 4 attempts in ~21 minutes, then "retries exhausted"; a longer outage needs a re-run (R2-3) |
| Auth Service | Login, refresh and user administration fail; existing access tokens keep working up to 15 min (APIM validates with cached JWKS) | Services cache service tokens until 5 min before expiry, so a short outage does not stop deliveries | At least 2 replicas (ADR-004) |
| PostgreSQL | API returns `503`; workers throw | Function messages are not completed, so Service Bus redelivers them; at 10 deliveries they go to the DLQ | Dead-letter AF writes final statuses after the database is back; the alert fires |
| Service Bus | Submission stores the job but cannot send | `201` is still returned; `queued_at` stays null | Timer AF re-sends after 2 minutes |
| Crash between commit and send | Job or pending task without a message | `sent_at` / `queued_at` stay null | Timer AF re-sends after 2 minutes (ADR-007, ADR-009) |
| Event Grid delay or loss | A file is uploaded but not verified | Event Grid retries delivery for 24 h by default | If it never arrives, the deadline fails the tasks with "file was not uploaded"; the user can see this and re-submit |
| Blob Storage | Uploads fail in the browser; Imp. AF / Delivery AF get transient errors | The browser retries blocks; workers rely on redelivery and backoff | Upload resumes with a fresh SAS before the deadline |
| SignalR Service | No live updates | Publishing is best effort and never fails the work | The client reloads job state on reconnect; the database is the source of truth (ADR-013) |
| Key Vault | Token signing fails (login, refresh); CMK unwrap is cached by Storage and PostgreSQL for a while | Login returns `503` | Key Vault has its own SLA; soft delete and purge protection prevent loss of keys (ADR-018) |
| Poison message | A message fails every time | Service Bus dead-letters it after 10 deliveries | Dead-letter AF writes a final status; the alert fires (ADR-014) |

### 7.3 Security and access

**Access matrix**

| Action | Anonymous | Team member | Submitter of the job | Admin | Service clients |
|---|---|---|---|---|---|
| Log in | Yes | – | – | – | – |
| Change own password | – | Yes | Yes | Yes | – |
| Browse destinations | – | Own teams with DocBridge enabled | – | – | – |
| Submit to a destination | – | Own teams with DocBridge enabled, otherwise `403` | – | – | – |
| See a job and its tasks | – | If a member of at least one destination team | Yes | – | – |
| Download a file | – | If a member of at least one team **the file** was sent to (S5) | Same rule | – | – |
| Delete a file everywhere | – | `404` | Yes | – | `dms-service`, only when the deleting user is the submitter |
| Manage users, teams, membership and the DocBridge flag | – | – | – | Yes | `auth-service`: only the teams of a user being created |
| Deliver and remove documents in the DMS | – | – | – | – | `delivery-worker` |

An admin has no access to jobs and files through the admin role; for that they must be a member of the team.

**Rules**
- Every endpoint except login, refresh and JWKS requires a JWT, checked at APIM and again in the service (ADR-005).
- "Not yours" is always `404`, never `403`, for jobs, files and downloads, so existence is not revealed (JS-7, ADR-012, ADR-015). Destinations answer `403`, both when browsing and at submission, with the same body whether the destination does not exist or belongs to another team.
- Sensitive data: documents (clinical), credentials, refresh tokens, file names. Documents never pass through our HTTP services; only IDs and statuses go through queues and SignalR (ADR-007, ADR-013).
- Upload SAS: create and write on one blob, HTTPS, until deadline + 15 min. Download SAS: read on one blob, 120 seconds, logged. Both are user delegation SAS: no storage account key exists in any configuration (ADR-008, ADR-015).
- Encryption at rest with customer-managed keys for staging, DMS documents and PostgreSQL (ADR-018); TLS everywhere.
- Secrets live only in Key Vault, each readable by its own service identity (ADR-001). GitHub has no Azure secret (ADR-020).
- Refresh tokens: hashed at rest, rotated, reuse revokes the family. JWT signing key: non-exportable in Key Vault.
- Rate limits at APIM; login lockout in Auth Service.
- Content Security Policy on the SPA (ADR-019).

**Users and passwords.** There is no public registration: only an administrator creates users, so nobody can claim an account by knowing an email. Accepted consequence: the administrator knows the first password until the user changes it; every creation, change and reset is in `auth_audit`. Disabling a user revokes their sessions; an access token already issued works for up to 15 minutes. Deliveries they already submitted finish while they remain a member of the team.

### 7.4 Testing

Release 1 covers unit and integration tests (S7). Each step's estimate includes its tests.

**Unit tests (xUnit, Vitest)**
- Task state machine: every allowed transition and every forbidden one (ADR-009).
- Aggregate job status for all combinations of task statuses.
- Submission validation: 0/1/100/101 files, 20/21 destinations, 2,000/2,001 pairs, 1 GB and 1 GB + 1 byte, unsupported types, bad SHA-256.
- Content-type sniffing per supported type and for a renamed file (e.g. `.exe` named `.pdf`).
- Failure classifier and backoff schedule; SAS builder (permissions, expiry, HTTPS only).
- SPA: mapping state, hashing worker on known vectors, upload state machine (expired SAS → new URL → resume), aggregate status in the client.

**Integration tests (Testcontainers: PostgreSQL, Azurite, Service Bus emulator)**
- **Race**: Creator AF and Imp. AF in both orders and in parallel, repeated 200 times; every task is queued exactly once and none stays `awaiting_upload`.
- Idempotency: duplicate Jobs, Tasks and upload messages produce no duplicate tasks, deliveries or DMS documents.
- Claim and lease: a crashed delivery (lease expires) is taken over; the attempts limit holds.
- Retries: transient DMS errors from a fake DMS → backoff messages are scheduled → "retries exhausted" after 4 attempts; permanent errors fail at once.
- Timer AF: deadline, re-queue of unsent jobs, tasks and removals, retention purge.
- Integrity: a blob overwritten after verification → `412` → failed; bytes that do not match the checksum → `422` from the DMS, the task fails and no document is stored.
- Deletion: delete before upload, during delivery and after delivery; the DMS callback from the submitter and from another user.
- Access: submission to another team, to a team without DocBridge, and to a folder of another binder `403`; other team's job / tasks / download `404`; a file sent to two teams downloads for members of either; delete by non-submitter `404`.
- Submission: the same `Idempotency-Key` twice creates one job; `uploads` keeps the order of `files`.
- Auth: creating a user with teams, repeating it after a DMS failure, disabled user, password change and reset revoke sessions, refresh rotation and reuse detection, expired and tampered JWT rejected by each service.
- Dead-letter AF: a message dead-lettered on each queue ends with a final status.

**Manual verification before the pilot**
- Upload of a 1 GB file; close the tab mid-upload and resume before the deadline.
- Admin UI: create a team with DocBridge enabled, a user in it, and binders; log in as that user and change the password; delete a delivered document in the DMS and see the job update.
- A full batch of 100 files × 20 destinations in dev, watching queue lengths and DMS load.

**Moved to Release 2 (R2-8)**: Playwright E2E for US-1..US-5 and load tests for the DoD performance targets.

### 7.5 Launch

- **Data migration.** None: DocBridge is a new system. The EF Core migration bundles create the three databases; the dev environment gets seed data, prod gets only the admin bootstrap.
- **Feature flag.** `teams.docbridge_enabled` in the DMS (ADR-016) is the flag: a team without it does not appear in the destination browser, and submissions to it are rejected.
- **Rollout.**
  1. Deploy to dev; manual verification (§7.4).
  2. Deploy to prod (approval in GitHub); enable **one pilot team**.
  3. After one week with no open alerts and the DoD metrics in range, enable 25% of teams.
  4. Then enable 100% of teams and review the metrics against the DoD.
- **Rollback.** Container Apps: re-activate the previous revision. Functions: redeploy the previous package from the pipeline. Migrations are backward compatible (ADR-020), so old code runs on the new schema. To stop new usage without a deploy: turn the DocBridge flag off for the teams in `/admin`; jobs already submitted finish.
- **Monitoring and alerts (step 33).**

| Alert | Threshold | DoD link |
|---|---|---|
| Dead-letter queue not empty | Any DLQ > 0 for 5 min | Reliability: no silent failure |
| Delivery failure rate | > 0.1% of finished tasks over 24 h (excluding user-caused reasons: not uploaded, deleted) | Reliability: ≤ 0.1% |
| Submission latency | p99 > 500 ms over 15 min | JS-3 |
| Destinations latency | p95 of `GET /dms/v1/teams` > 1 s over 15 min | JS-1 |
| Stuck work | Pending tasks older than 30 min, or unqueued jobs older than 10 min | Reliability: every task ends |
| Availability | Availability test on `/api` < 99.9% monthly | Availability 99.9% |
| Key Vault / CMK | Key access failures | Security |

---

## 8. Open questions and risks

| # | Question / risk | Impact | Owner |
|---|---|---|---|
| Q1 | Data residency: must documents stay in their region, and may file names be stored centrally? | R2-1, ADR-017 | Client |
| Q2 | Upload deadline of 24 h: confirm with users that it is long enough for very large batches | Steps 14, 21 | Client |
| Q3 | API Management tier: Standard v2 with VNet integration is proposed; confirm cost and the private networking setup | Step 2 | Artyom |
| R1 | DoD performance targets are not load-tested before the pilot (S7) | The pilot may find capacity issues | Mitigated by the staged rollout and alerts; load tests in R2-8 |
| R2 | One engineer, no contingency in 90.5 days | Schedule | Track per step; re-plan at the end of US-2 |
