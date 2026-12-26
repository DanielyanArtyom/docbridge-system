# ADR-001: Service decomposition: microservices vs. a single application

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 05.12.2026 |
| Related | Blueprint PAS-001 §2 Context, §3 Security, §5 High level design |

## Context

The client already runs a document management system (DMS): a permission-controlled store of teams, binders, folders and documents. It is their core product and it keeps running as is. DocBridge is a new system, written from scratch, that improves the DMS from the outside: it takes a set of files, distributes them to many destinations in a single action, and delivers them into the DMS through its API.

The DMS owns the teams, binders and folders. DocBridge owns jobs, tasks and staged files. A user, created by an administrator, must log in and receive a JWT. Two security requirements apply to the whole system: no credentials, API keys or secrets may appear in source code (they are injected at runtime through environment variables or a secrets manager), and every API endpoint must reject unauthenticated requests. Each service owns its own storage, with no cross-service joins.

## Decision required

How do we split the system into deployable services: which parts are separate services and which live together?

## Alternatives evaluated

### 1. Build the feature inside the existing DMS

DocBridge becomes a module of the DMS codebase and shares its database, authentication and deployment.

| Pros | Cons |
|---|---|
| No new infrastructure, no network calls between DocBridge and the DMS | Changes the client's production core product instead of adding a system next to it; our work rides on its release cycle and risks its stability |
| Reuses the DMS's existing users and permissions directly | Batch processing (queues, workers, large file staging) has a very different load profile and would scale together with the DMS |
| | Solves a different problem: DocBridge is a standalone web application that delivers files into the document platform through its API, not a part of the platform |

### 2. One new application: DocBridge with built-in authentication, next to the DMS

DocBridge is a single deployable that contains the API, authentication and job handling, and calls the DMS API.

| Pros | Cons |
|---|---|
| Simplest to build, run and debug: one deployable, one database, no calls between our own components | The JWT signing key and the credential store share a deployment, a database and a failure domain with file processing; a compromise of the processing side exposes the ability to issue tokens and the users' credentials |
| Cheapest to operate | Every part of the application needs access to every secret, so secrets cannot be separated by least privilege |
| | Authentication cannot be scaled, secured or replaced independently of job processing |

### 3. Separate services: Auth Service, DocBridge API, and the existing DMS Service

Auth Service handles users, login and JWTs. DocBridge API handles submissions, job statuses and downloads. The DMS Service stays what it is. Each service owns its own storage and other services read its data only through its API.

| Pros | Cons |
|---|---|
| DocBridge is independent of the DMS: the DMS is used only through its public API, and a DocBridge outage does not touch it | More moving parts: more deployments, more configuration, harder end-to-end debugging |
| Only Auth Service holds the JWT signing key and the credential store; every other service verifies tokens with the public key only | Network calls replace in-process calls, so latency and partial failure must be handled (for example, reading teams and binders from the DMS) |
| Secrets are split per service with their own access rights, so a compromise of DocBridge API or the delivery functions cannot issue tokens or expose users' credentials | No cross-service joins: data from other services is fetched through APIs, never queried directly |
| Each service is deployed and scaled on its own | |

## Decision

**Option 3: separate Auth Service, DocBridge API and the existing DMS Service.**

DocBridge is a standalone web application that delivers files into the existing document platform through its API, so it is a separate system from the DMS and does not touch its code or data. This rules out Option 1.

Authentication is its own service to isolate the most sensitive secrets: the JWT signing key and the users' credentials. Only Auth Service holds them; the other services need only the public key to verify tokens. This supports both security requirements: secrets are split across services and kept out of source code, and the one component that issues tokens is small and isolated. This is what separates Option 3 from Option 2.

The benefit holds only if access rights are actually split: each service gets access only to its own secrets and its own storage in the secrets manager. If every service can read every secret, the separation gives nothing.

We knowingly accept the cost: more services to deploy and debug, and network calls between them.

## Ratified by
Artyom Danielyan