# ADR-016: DocBridge users and their identity in the DMS

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 08.12.2026, revised 26.12.2026 |
| Related | Blueprint PAS-001 §2 Assumptions, §3 Security, §4 JS-1, JS-6, JS-7, §6 US-1, US-2, ADR-001, ADR-005, ADR-007, ADR-012, ADR-015 |

## Context

Auth Service handles login and issues JWTs (ADR-001). Teams, binders, folders and documents live in the DMS. A user sees only the parts of the hierarchy they may access (§2), and every access decision in DocBridge depends on that:

- the destination browser lists only accessible destinations, in under 1 second for up to 50 teams (JS-1, US-1);
- a submission to an inaccessible destination is rejected, even if sent straight to the API (JS-1);
- a user sees jobs whose destinations are in their teams (JS-6) and downloads files on the same basis (ADR-015).

Delivery happens later, in Delivery AF, when the user may be offline (ADR-007). For clinical trial documents, the DMS must record who actually submitted a document, not a technical account, so its audit trail stays truthful.

An administrator creates every user together with their teams (§2 Assumptions). Access is decided by team membership only, and only teams with DocBridge enabled are offered (US-1).

An earlier version of this ADR kept a user in both services and linked the two accounts at sign-up. That gave one person two IDs, two emails and two "disabled" flags to keep in step.

## Decision required

Where does a user exist, who owns membership, and on whose behalf does DocBridge read permissions from the DMS and deliver files into it?

## Alternatives evaluated

### 1. One user in Auth Service; the DMS stores only user IDs and owns membership

Auth Service holds the user and their credentials. The DMS holds `team_members` with the same user ID and the DocBridge flag of each team. The browser and DocBridge API call the DMS with the user's JWT; workers use a service credential and name the submitter.

| Pros | Cons |
|---|---|
| One user ID everywhere; nothing to link or synchronize | Creating a user touches two databases, so a failure in between must be handled |
| Passwords stay in one small service (ADR-001) | The DMS does not know names and emails; the admin UI reads them from Auth Service |
| The DMS keeps deciding permissions and records the real submitter | The service credential of the workers is powerful and must be guarded closely |
| Works when the user is offline: Delivery AF needs no user token | |

### 2. A user in each service, linked at sign-up

The DMS and Auth Service each have their own user record; Auth Service stores the ID of the linked DMS user.

| Pros | Cons |
|---|---|
| Fits a DMS that has its own accounts and cannot use ours | Two IDs, two emails and two "disabled" flags for one person |
| | Linking needs proof that the DMS account belongs to the user: OAuth consent or a verified email |

### 3. DMS as the identity provider (single sign-on)

Users log in with their DMS account; Auth Service issues the DocBridge JWT after the DMS login and stores no passwords.

| Pros | Cons |
|---|---|
| No password store in DocBridge at all | Requires the DMS to act as an OpenID Connect provider |
| | Contradicts ADR-001, which isolates credentials in Auth Service |

### 4. Copy DMS permissions into DocBridge

DocBridge syncs teams, binders and membership from the DMS and decides access itself.

| Pros | Cons |
|---|---|
| Fast access checks from our own database | A second copy of permissions that is always somewhat stale: a removed member can still submit until the next sync |
| | Breaks the rule that each service owns its data and others read it through its API (ADR-001) |

## Decision

**Option 1: one user in Auth Service; the DMS stores only user IDs and owns membership.**

Each fact has one owner: who a person is belongs to Auth Service, what they may access belongs to the DMS. There is nothing to link or synchronize (unlike option 2), credentials stay isolated (unlike option 3), and there is no stale copy of permissions (unlike option 4). Option 2 becomes necessary only if DocBridge has to work with a DMS that keeps its own accounts.

Specifics of the decision:

- **Access rule.** A user can use DocBridge for a team when two facts in the DMS hold: they are in `team_members`, and the team has `docbridge_enabled`. There are no roles and no per-user overrides in Release 1.
- **Creating a user.** Auth Service stores the user as not activated, adds the memberships through the DMS API, then activates the user. If the DMS call fails, the user cannot log in and the administrator repeats the request. The administrator sets the first password; the user can change it.
- **JWT.** The token carries the user ID and the role `user` or `admin`, never the teams: membership can change while a token is valid. DocBridge API and the DMS both accept the token, and each checks the audience itself.
- **Browsing.** The client reads teams, binders and folders from the DMS Service through the Gateway, with the user's JWT. DocBridge API is not on this path and has no routes for this data: the DMS owns it and serves it.
- **Service credential.** Delivery runs without the user, so Delivery AF calls the DMS with a client-credentials token and names the submitter. Its scopes allow only storing and removing documents. The credential is in Key Vault and readable only by the workers (ADR-001). DocBridge API does not have it.
- **Access is checked twice.**
  - At submission, DocBridge API makes one call to the DMS for all destinations. The DMS checks membership, the DocBridge flag, and that the folder belongs to the binder and the binder to the team. If any destination fails, the whole submission is rejected (JS-1).
  - At delivery, the DMS checks membership again as part of storing the document. If the user left the team in between, the task fails with "permission denied" as a permanent error (ADR-014).
- **Short cache for reading.** For the job list (JS-6) and downloads (ADR-015), DocBridge API caches the list of a user's teams for 60 seconds. Browsing, submission and delivery never use the cache.
- **DocBridge flag.** An administrator turns DocBridge on for a team in the DMS. Turning it off hides the team from the destination browser and rejects new submissions; deliveries already accepted finish.

We knowingly accept a user creation that spans two services, a service credential that must be guarded closely, and up to 60 seconds of stale membership in the job list and downloads.

## Ratified by
