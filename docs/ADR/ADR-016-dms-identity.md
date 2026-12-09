# ADR-016: DocBridge users and their identity in the DMS

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 08.12.2026 |
| Related | Blueprint PAS-001 §2 Assumptions, §3 Security, §4 JS-1, JS-6, JS-7, §6 US-1, US-2, ADR-001, ADR-005, ADR-007, ADR-012, ADR-015 |

## Context

DocBridge has its own Auth Service: users sign up, log in and receive a DocBridge JWT (ADR-001). But teams, binders, folders and the permissions on them live in the DMS. A user sees only the parts of the hierarchy they may access (§2), and every access decision in DocBridge depends on that:

- the destination browser lists only accessible destinations, in under 1 second for up to 50 teams (JS-1, US-1);
- a submission to an inaccessible destination is rejected, even if sent straight to the API (JS-1);
- a user sees jobs whose destinations they can access (JS-6) and downloads files on the same basis (ADR-015).

Delivery happens later, in Delivery AF, when the user may be offline (ADR-007). For clinical trial documents, the DMS must record who actually submitted a document, not a technical account, so its audit trail stays truthful.

Every user belongs to a team, assigned at sign-up (§2 Assumptions). Only teams with DocBridge enabled are offered (US-1).

The DMS API is the client's. What it supports for authentication and acting on behalf of a user is not yet confirmed.

## Decision required

How is a DocBridge user tied to their DMS identity, and on whose behalf does DocBridge read permissions from the DMS and deliver files into it?

## Alternatives evaluated

### 1. Link the DMS account at sign-up; DocBridge calls the DMS as itself, on behalf of the linked user

At sign-up the user proves they own a DMS account, and Auth Service stores the DMS user ID. DocBridge calls the DMS API with its own service credential and names the DMS user it acts for; the DMS checks that user's permissions and records them as the author.

| Pros | Cons |
|---|---|
| Works when the user is offline: Delivery AF needs no user token | Requires the DMS API to accept "act on behalf of user X" from a trusted service |
| No user tokens or refresh tokens stored in DocBridge | The service credential is powerful: whoever holds it can act as any linked user, so it must be guarded closely |
| The DMS keeps deciding permissions and records the real submitter | |
| Keeps DocBridge's own sign-up and login, as the Blueprint and ADR-001 require | |

### 2. Store each user's delegated DMS tokens

The user signs in to the DMS once through OAuth; DocBridge stores their refresh token and calls the DMS with a user access token.

| Pros | Cons |
|---|---|
| The DMS sees a real user token on every call; no special service privilege | DocBridge stores a long-lived refresh token for every user: a large store of secrets to protect |
| | A token that expires or is revoked between submission and delivery fails deliveries |
| | Every worker that calls the DMS needs a way to get a fresh user token |

### 3. DMS as the identity provider (single sign-on)

Users log in with their DMS account; Auth Service issues the DocBridge JWT after the DMS login and stores no passwords.

| Pros | Cons |
|---|---|
| No password store in DocBridge at all; one login for the user | Requires the DMS to act as an OpenID Connect provider |
| The link between DocBridge and DMS users is given by the login itself | Contradicts the Blueprint, which has DocBridge's own sign-up and credential store (ADR-001) |
| | Calls to the DMS on behalf of an offline user still need option 1 or 2 |

### 4. Copy DMS permissions into DocBridge

DocBridge syncs teams, binders and permissions from the DMS and decides access itself, calling the DMS with a service account.

| Pros | Cons |
|---|---|
| Fast access checks from our own database | A second copy of permissions that is always somewhat stale: a revoked user can still submit until the next sync |
| | Breaks the rule that each service owns its data and others read it through its API (ADR-001) |
| | The DMS audit trail shows the service account, not the submitter |

## Decision

**Option 1: link the DMS account at sign-up; DocBridge calls the DMS with its own service credential, on behalf of the linked user.**

Delivery runs when the user may be offline, so DocBridge must be able to act for the user without a live user token. Option 1 does that without storing any user tokens (option 2), keeps the DMS as the only place that decides permissions (unlike option 4), and keeps the DMS audit trail truthful. Single sign-on (option 3) would remove our password store, but it contradicts the Blueprint's own sign-up and still needs option 1 for offline delivery.

This decision rests on one assumption about the DMS API: it accepts calls from a trusted service that name the user to act for, checks that user's permissions, and records them as the author. **If the DMS cannot do this, option 2 is the fallback.**

Specifics of the decision:

- **Linking.** During sign-up, the user signs in to the DMS through its OAuth consent screen once. Auth Service stores only the DMS user ID, not the DMS token. If the DMS has no OAuth, the fallback is a verified email that matches the DMS account. A user with no DocBridge-enabled team cannot complete sign-up (§2 Assumptions).
- **JWT claim.** The DocBridge JWT carries the DMS user ID, so DocBridge API and the workers know whom to act for without calling Auth Service.
- **Service credential.** DocBridge's credential for the DMS API is kept in Key Vault and readable only by DocBridge API and the DocBridge workers (ADR-001). Auth Service does not get it.
- **Access is checked twice.**
  - At submission, DocBridge API asks the DMS whether the user may upload to each destination and rejects the whole submission otherwise (JS-1).
  - At delivery, the DMS checks again. If the user lost access in between, the task fails with "permission denied" as a permanent error (ADR-014).
- **Short cache for reading.** For browsing (US-1), the job list (JS-6) and downloads (ADR-015), DocBridge API caches a user's accessible teams and binders for 60 seconds, to meet the 1-second target. Submission and delivery never use the cache.
- **DocBridge-enabled teams.** The list of teams with DocBridge enabled is kept in the DocBridge database and managed by an administrator. The destination browser shows only teams that are both enabled and accessible to the user.

We knowingly accept a powerful service credential that must be guarded closely, a dependency on an "act on behalf of" capability in the DMS API that is not yet confirmed, and up to 60 seconds of stale access data in read-only views.

## Ratified by

