# ADR-016: Users and access to the DMS

**Status:** Proposed · **Date:** 02.01.2027 · **Related:** Blueprint §2, §3, §6, ADR-001, ADR-005, ADR-013, ADR-014, ADR-015, ADR-020, ADR-021

## Context

Auth Service signs users in, the DMS decides what they may access. Files are delivered later, when the user may be offline, but the DMS must record the real submitter. Where does a user exist, who owns membership, and how does DocBridge act for the user?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. User in Auth Service, membership in the DMS, one user ID** | One ID everywhere, nothing to synchronize; the DMS records the real submitter | Creating a user touches two databases; the credential of Delivery AF must be guarded closely |
| 2. A user in each service, linked | Would fit a DMS with its own accounts | Two IDs and two "disabled" flags for one person |
| 3. The DMS signs users in | One database for users and teams | Passwords are no longer isolated (ADR-001) |
| 4. Copy membership into DocBridge | Fast checks | The copy is always somewhat out of date |

## Decision

**Option 1.** Who a person is belongs to Auth Service, what they may access belongs to the DMS. We accept that in Release 1 users and teams change only through the initial data, and nobody can change their password.

**Access**

- **Rule.** A user can send files to a team if they are a member and the team has DocBridge enabled. There are no roles and no permissions per binder in Release 1.
- **Initial data.** Each service loads its own part, with the same fixed user IDs (ADR-020). Every user is in at least one team.
- **Checked twice.** At submission the DMS checks all destinations in one call; if one fails, the whole batch is rejected. At delivery it checks the membership again; if the submitter left the team, the task fails with "permission denied".
- **Cache.** The teams of a user are kept for 60 seconds, only for the job list and status updates.
- **DocBridge turned off for a team.** No new deliveries. Accepted ones finish, and jobs and documents stay available.
- **Disabled user.** Their sessions end, but the current JWT works for up to 15 minutes. Accepted deliveries finish, and upload links work until they expire.

**Tokens**

- **User token.** User ID, name and the services it is meant for, never teams. Valid for 15 minutes, renewed through the session.
- **Service token.** For our components, with scopes instead of a user. Release 1 has one: `documents:ingest`, with which Delivery AF stores a document in the name of the submitter.
- An operation accepts user tokens or service tokens, never both.
- Credentials are in Key Vault, and each component reads only its own. DocBridge API has none: it uses the JWT of the user.

**Release 3: user management**

- **Administrator role.** Stored in Auth Service, carried in the JWT, checked by the Gateway (ADR-005). It opens the admin operations only, not jobs or files. An administrator can give the role and take it away; the change works after the JWT is renewed.
- **Super administrators.** Two, from the initial data. The mark cannot be changed through the API, and they always keep the role. Only another active super administrator can disable them or set their password; Auth Service checks this in its database. So one always remains.
- **Creating a user.** Auth Service stores the user as not activated, adds them to teams in the DMS (scope `memberships:write`), then activates them. If the DMS call fails, the administrator safely repeats it. An administrator needs no team.
- **Last team.** A user cannot be removed from it; to close access, disable the user.
- **Password.** Users can change their own, which ends their other sessions.
