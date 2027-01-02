# ADR-018: Encryption at rest

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, ADR-006, ADR-010, ADR-020

## Context

Files must be encrypted at rest using a cloud key management service. Azure encrypts everything by default with keys that Microsoft manages. Who controls the keys for clinical documents and the databases?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Our own keys in Key Vault** | We can rotate and revoke them; every use is logged for an audit | A deleted or disabled key makes the data unreadable |
| 2. Microsoft-managed keys | Nothing to do | We cannot revoke them or audit their use |
| 3. Encryption in the browser | Staging never holds readable files | Sharing keys with browsers is hard; Imp. AF has to decrypt anyway (ADR-010) |

## Decision

**Option 1.** It meets the requirement directly and lets us show an auditor who controls the keys. We accept that a mistake with a key can stop all three services.

- **Where.** One key each for staging, the document storage of the DMS and the PostgreSQL server.
- **Not covered.** Service Bus, SignalR Service, the storage of the Function apps and the SPA: they hold no documents.
- **Access.** Only storage and PostgreSQL use the keys, through Managed Identities. Our services and people do not.
- **Protection.** Soft delete and purge protection are on.
- **Rotation.** Automatic, once a year. The address of a key is configured without a version, and the old version stays enabled for at least 24 hours.
- **PostgreSQL** gets its key when the server is created; it cannot simply be added later.
- **Locally** there are no such keys, so real documents are never loaded there.

**Check first:** does the Burstable tier of dev support our own keys? If not, dev uses Microsoft-managed keys and holds no real documents.
