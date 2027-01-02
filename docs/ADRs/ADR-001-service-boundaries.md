# ADR-001: Service boundaries: how to split the system and who owns the data

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 02.01.2027 |
| Related | Blueprint PAS-001 §2 Context, §3 Security, §5 High level design, §6 User Flow, ADR-005, ADR-013 |

## Context

The system has three parts, and we build all of them: authentication, the Document Management System (DMS) and DocBridge, which delivers batches of files into the DMS. There are no external systems.

The parts differ in nature. Authentication holds the most sensitive secrets: the passwords and the JWT signing key. The DMS holds teams, binders, folders and documents, and decides who may access them. DocBridge processes up to 2,000 deliveries per batch and files of up to 1 GB, so its load comes in spikes.

An earlier design mixed the three parts. The same user was stored in two databases under two IDs, and teams, binders and folders were served by two different APIs. It was unclear which copy was correct and which service to call.

## Decision required

How do we split the system into services, and which service owns each piece of data?

## Alternatives evaluated

### 1. One application

Authentication, the DMS and DocBridge are modules of one deployable with one database.

| Pros | Cons |
|---|---|
| Simplest to build, run and debug; no network calls between the parts | File processing runs next to the passwords and the signing key, so a compromise of one exposes the other |
| One transaction can cover users, teams and jobs | Spikes of batch processing scale and slow down the whole system |
| | Nothing stops one module from reading another module's tables, which is how the parts got mixed before |

### 2. Two services: the DMS, and DocBridge with built-in authentication

DocBridge signs users in and issues the tokens that the DMS also accepts.

| Pros | Cons |
|---|---|
| One service fewer to deploy and run | The DMS depends on DocBridge just to know who the user is |
| | The passwords and the signing key still share a deployment with file processing |

### 3. Three services, each the only owner of its data

Auth Service, DMS Service and DocBridge Service. Each has its own storage. Other services keep only IDs and read the rest through the owner's API.

| Pros | Cons |
|---|---|
| Every fact has one owner, so there are no two copies to disagree | More to deploy, configure and debug |
| Only Auth Service holds the passwords and the signing key | Calls between services add latency and can fail |
| DocBridge can scale and fail without taking the DMS down | Creating a user touches two services, so a failure in between must be handled |

## Decision

**Option 3: three services, each the only owner of its data.**

It is the only option that both isolates the passwords and the signing key and gives every entity one owner. We knowingly accept more services to run and network calls between them.

### Who owns what

Every entity has exactly one owner. Other services keep only what is listed here and read the rest through the owner's API. No service reads another service's database.

| Entity | Owner | What the other services keep |
|---|---|---|
| User, password, sessions | Auth Service | DMS: the user ID only. DocBridge: the user ID, and the name of the submitter at the moment of submission, for the job history |
| Organization, region, team, team membership, "DocBridge enabled" flag of a team | DMS Service | DocBridge: the team ID and region of each destination, and the team name at the moment of submission, for the job history |
| Binder, folder | DMS Service | DocBridge: the ID, and the name at the moment of submission, for the job history |
| Document (a file after delivery) | DMS Service | DocBridge: the document ID |
| Job, task, statuses and failure reasons | DocBridge Service | DMS: the task ID on the document, so a repeated delivery does not create a second copy |
| Staged file, integrity check result | DocBridge Service | None |

### Who calls whom

Only the calls listed here may appear on the diagrams and in the TDD. All API calls of the client go through the Gateway.

| From | To | Why | On whose behalf |
|---|---|---|---|
| Client | Auth Service | Sign in, refresh the session, sign out | User |
| Client | DMS Service | Browse teams, binders and folders; get a download link for a document | User |
| Client | DocBridge API | Submit a job, read jobs and statuses, get upload links, get a connection for status updates | User |
| Client | Staging (Azure Blob) | Upload file content directly | Short-lived SAS link issued by DocBridge API |
| Client | Document storage of the DMS (Azure Blob) | Download a document directly | Short-lived SAS link issued by the DMS Service |
| Client | SignalR Service | Receive status updates | Short-lived token issued by DocBridge API |
| Creator AF, Imp. AF, Delivery AF, Timer AF, Dead-letter AF | SignalR Service | Publish status changes (ADR-013) | Service |
| DocBridge API | SignalR Service | Decide which client receives the updates of which job (ADR-013) | Service |
| DocBridge API | DMS Service | Ask whether the user may use these destinations, and which teams the user is in. The DMS decides, DocBridge only asks | User |
| Gateway | Auth Service | Get the public keys that verify a JWT | Service |
| DMS Service, DocBridge API | Auth Service | Get the same public keys: each service verifies the token itself as well (ADR-005) | Service |
| Delivery AF | Auth Service | Get a service token | Service |
| Delivery AF | DMS Service | Deliver a file | Service, naming the submitter |

### Specifics

- **The DMS decides access, DocBridge only asks.** DocBridge API asks at submission, so that a request sent past the interface is rejected before anything is uploaded. The DMS checks again when it stores the document, because the user may have left the team in between.
- **Teams, binders, folders and documents are served only by the DMS.** The client reads them from the DMS through the Gateway, and downloads documents with a link from the DMS (ADR-015). DocBridge API has no routes for them.
- **Names in the job history are a deliberate copy.** DocBridge stores the names of teams, binders and folders and the name of the submitter at the moment of submission, so an old job stays readable after a rename. The name of the submitter comes from the JWT, so DocBridge does not call Auth Service for it. They are never used to decide access.
- **A user spans two services.** Auth Service stores the user, the DMS stores their teams under the same user ID. In Release 1 both parts come from the initial data, and each service writes only its own (ADR-016, ADR-020).
- **Dependencies go one way in Release 1.** The DMS never calls DocBridge. The only exception comes in Release 2 with file deletion: the DMS will tell DocBridge that a document was deleted.
- **Release 3 adds user management** (ADR-016). Auth Service will also own the administrator role, the client will manage users in Auth Service and teams, binders and folders in the DMS Service, and Auth Service will call the DMS Service to add a new user to their teams. The client will also change the destinations of a job in DocBridge API (ADR-012).

## Ratified by

