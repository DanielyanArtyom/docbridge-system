# ADR-016: Users and access to the DMS

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 02.01.2027 |
| Related | Blueprint PAS-001 §2 Assumptions, §3 Security, §4 JS-1, JS-6, JS-7, JS-10, §6 US-1, US-2, US-3, US-5, US-6, ADR-001, ADR-005, ADR-007, ADR-008, ADR-013, ADR-014, ADR-015, ADR-020, ADR-021 |

## Context

Auth Service signs users in and issues JWTs, and the DMS Service owns teams, binders, folders and documents (ADR-001). Every access decision in the system depends on both:

- the destination browser shows only the user's teams, in under 1 second for up to 50 teams (JS-1, US-3);
- a submission to a destination of another team is rejected, even if it is sent straight to the API (US-4);
- a user sees the jobs sent to their teams (JS-6, US-5) and downloads the documents of their teams (JS-7, US-6).

Delivery happens later, in Delivery AF, when the user may be offline (ADR-007). For clinical trial documents, the DMS must record who submitted a document, not a technical account, so its history stays truthful.

Access is decided by team membership only. In Release 1 users and their teams come from the initial data in every environment, including production. Managing them in the app is planned for Release 3 (US-2).

An earlier version of this decision kept a user in both services and linked the two accounts at sign-up. One person had two IDs, two emails and two "disabled" flags to keep in step.

## Decision required

Where does a user exist, who owns membership, and on whose behalf does DocBridge ask the DMS and deliver files into it?

## Alternatives evaluated

### 1. One user in Auth Service; the DMS stores only user IDs and owns membership

Auth Service holds the user and their credentials. The DMS holds the members of each team by the same user ID. The browser and DocBridge API call the DMS with the user's JWT; Delivery AF uses a service token and names the submitter.

| Pros | Cons |
|---|---|
| One user ID everywhere; nothing to link or synchronize | Creating a user touches two databases, so a failure in between must be handled |
| Passwords stay in one small service (ADR-001) | The DMS does not know names and emails; a screen that needs them has to read them from Auth Service |
| The DMS keeps deciding access and records the real submitter | The service token of Delivery AF can store a document in the name of any user, so its credential must be guarded closely |
| Works when the user is offline: Delivery AF needs no user token | |

### 2. A user in each service, linked together

The DMS and Auth Service each have their own user record; Auth Service stores the ID of the linked DMS user.

| Pros | Cons |
|---|---|
| Would fit a DMS that has its own accounts and cannot use ours | Two IDs, two emails and two "disabled" flags for one person |
| | Our DMS has no accounts of its own, so the link solves a problem we do not have |

### 3. The DMS signs users in

The DMS holds the users and their passwords, and Auth Service disappears or only issues tokens.

| Pros | Cons |
|---|---|
| Users and their teams are in one database, so creating a user is one transaction | Contradicts ADR-001, which keeps passwords and the signing key away from everything else |

### 4. Copy teams and membership into DocBridge

DocBridge synchronizes teams, binders and membership from the DMS and decides access itself.

| Pros | Cons |
|---|---|
| Fast access checks from our own database | A second copy of permissions that is always somewhat stale: a removed member can still submit until the next synchronization |
| | Breaks the rule that each entity has one owner (ADR-001) |

## Decision

**Option 1: one user in Auth Service; the DMS stores only user IDs and owns membership.**

Each fact has one owner: who a person is belongs to Auth Service, what they may access belongs to the DMS. There is nothing to link or synchronize (unlike option 2), credentials stay isolated (unlike option 3), and there is no stale copy of permissions (unlike option 4).

### Users

- **Access rule.** A user can send files to a team when two facts in the DMS hold: they are a member, and the team has DocBridge enabled. There are no roles and no permissions per binder in Release 1.
- **Initial data.** Users come from the part of Auth Service, teams, binders, folders and membership from the part of the DMS (ADR-020). Both use the same fixed user IDs, so the two services do not call each other. Every user is in at least one team.
- **DocBridge flag.** When DocBridge is turned off for a team, the team disappears from the destination browser and new deliveries to it are refused. Deliveries accepted before that finish, and the existing jobs and files stay available to the members.

### Tokens

- **User token.** The JWT carries the user ID and the name, never the teams, because membership can change while a token is valid. The name is there for the job history (ADR-001). The token lists the services it is meant for, and each service checks that it is listed (ADR-005). It is valid for 15 minutes and renewed through the session.
- **Service token.** Auth Service issues it to our own components for their client credentials. It carries scopes instead of a user, and each operation accepts either user tokens or service tokens, never both. Release 1 has one scope:

| Scope | Who has it | What it allows in the DMS |
|---|---|---|
| `documents:ingest` | Delivery AF | Store a delivered document, naming the submitter |

- **Credentials.** They are in Key Vault, and each component can read only its own. DocBridge API has none: it calls the DMS only with the JWT of the user.

### Checking access

- **Twice for every delivery.** At submission DocBridge API makes one call to the DMS for all destinations. The DMS checks the membership, the DocBridge flag, and that the folder belongs to the binder and the binder to the team. If one fails, the whole request is rejected. At delivery, the DMS checks the membership of the submitter again. If they left the team in between, the task fails with "permission denied" and is not retried (ADR-014).
- **Short cache for reading.** For the job list and status updates (ADR-013), DocBridge API keeps the list of a user's teams for 60 seconds. Browsing, submitting, delivering and downloading (ADR-015) never use this cache.

### When a user is disabled

- A user is disabled by the flag in the initial data. Auth Service then ends their sessions, so they get no new JWT. The JWT they already have works until it expires, up to 15 minutes.
- Deliveries they submitted earlier finish, and upload links they already have work until they expire (ADR-008), because the user is still a member of the team. The DMS knows nothing about disabled users, and Release 1 has no way to stop such deliveries.

### Release 3: user management

These rules are agreed, but not built in Release 1:

- **Administrator role.** Auth Service stores it and puts it in the JWT, and only the Gateway checks it (ADR-005). It opens the admin operations of Auth Service and the DMS Service and nothing else: an administrator who is not a member of a team does not see its jobs and files. An administrator can appoint another one and take the role away. A change of role takes effect when the JWT is renewed, up to 15 minutes later.
- **Super administrators.** Two administrators come with the initial data and are marked as super administrators. The mark cannot be given or taken away through the API. Such a user always keeps the administrator role. Only another active super administrator can disable them or set a new password for them. Auth Service checks this in its own database, not in the JWT. So at least one always remains, and the system cannot be left without an administrator.
- **Creating a user.** Auth Service stores the user as not activated, adds them to the teams through the DMS API with a scope of its own, `memberships:write`, then activates them. If the DMS call fails, the user cannot sign in, and the administrator repeats the request; repeating it is safe. An administrator can be created without a team, and then there is no DMS call.
- **The last team.** The DMS refuses to remove a user from their last team. To close access completely, the administrator disables the user in Auth Service.
- **Password.** A user can change their own password, and this ends their other sessions.

We knowingly accept that in Release 1 users and teams change only through the initial data and a user cannot change their password, a service credential that must be guarded closely, up to 60 seconds of stale membership in the job list, and up to 15 minutes in which a disabled user keeps their access.

## Ratified by

