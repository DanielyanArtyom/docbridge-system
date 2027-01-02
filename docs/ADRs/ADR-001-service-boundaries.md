# ADR-001: Service boundaries: how to split the system and who owns the data

**Status:** Proposed · **Date:** 02.01.2027 · **Related:** Blueprint §2, §3, §5, §6, ADR-005, ADR-013, ADR-016

## Context

We build authentication, the DMS and DocBridge ourselves. An earlier design mixed them: users were stored twice, and two APIs served the same teams. How do we split the system, and who owns each piece of data?

## Options

| Option | Pros | Cons |
|---|---|---|
| 1. One application | Simplest to build and run | File processing runs next to passwords and the signing key; batch spikes slow everything down |
| 2. Two services: DMS, and DocBridge with sign-in | One service fewer | The DMS depends on DocBridge to know the user; passwords still sit next to file processing |
| **3. Three services: Auth, DMS, DocBridge** | One owner per entity; passwords are isolated; DocBridge scales and fails alone | More to deploy; calls between services can fail |

## Decision

**Option 3.** Only it isolates the passwords and gives every entity one owner. We accept more services and network calls between them.

**Who owns what.** Other services keep only the ID and read the rest through the owner's API. No service reads another service's database.

- **Auth Service:** users, passwords, sessions
- **DMS Service:** organization, regions, teams, membership, the "DocBridge enabled" flag, binders, folders, documents. It also keeps the task ID on a document, so a repeated delivery makes no second copy
- **DocBridge Service:** jobs, tasks, statuses, staged files, integrity results. It also keeps the region of each destination and the names of the submitter, teams, binders and folders as they were at submission. These names are only for the job history, never for access

**Who calls whom.** Other calls are not allowed. API calls of the client go through the Gateway.

- **Client → Auth Service:** sign in, refresh, sign out
- **Client → DMS Service:** browse teams, binders and folders; get a download link
- **Client → DocBridge API:** submit a job, read jobs, get upload links and a connection for status updates
- **Client → staging, document storage of the DMS:** upload and download with a SAS link
- **Client → SignalR Service:** receive status updates
- **DocBridge API → DMS Service:** may the user use these destinations, and which teams are they in? The DMS decides
- **DocBridge API → SignalR Service:** decide which client gets the updates of which job (ADR-013)
- **All five workers → SignalR Service:** publish status changes (ADR-013)
- **Delivery AF → Auth Service, DMS Service:** get a service token, deliver a file in the name of the submitter
- **Gateway, DMS Service, DocBridge API → Auth Service:** public keys that verify a JWT (ADR-005)

**Later releases**

- **Release 2:** the DMS tells DocBridge that a document was deleted. In Release 1 the DMS never calls DocBridge.
- **Release 3:** Auth Service owns the administrator role and calls the DMS to add a new user to teams; the client manages users, teams, binders and folders (ADR-016) and changes the destinations of a job (ADR-012).
