# ADR-018: Encryption at rest

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Security, §5 High level design, ADR-002, ADR-006, ADR-007, ADR-008, ADR-010, ADR-013, ADR-017, ADR-019, ADR-020, ADR-022 |

## Context

Files are encrypted at rest using a cloud key management service (§3 Security). Clinical documents are stored in two storage accounts: staging, until 30 days after the job completes, and the document storage of the DMS, for good (ADR-006). The three databases share one PostgreSQL server and hold password hashes, team membership and names of files, teams and users. Release 1 runs in one region (ADR-017).

All Azure Storage and Azure Database for PostgreSQL data is encrypted at rest by default with keys that Microsoft manages. The question is who controls the keys. Queues and SignalR messages carry only IDs and statuses, never document content (ADR-007, ADR-013).

## Decision required

Which keys encrypt files and database data at rest, and who controls them?

## Alternatives evaluated

### 1. Customer-managed keys in Azure Key Vault

Blob Storage and PostgreSQL encrypt with keys that we create and hold in Key Vault; they reach the keys through Managed Identity.

| Pros | Cons |
|---|---|
| We control the keys: we can rotate, disable or revoke them, which makes all data under a key unreadable | If a key is disabled or deleted by mistake, the data becomes unreadable: an outage we cause ourselves |
| Key use is logged in Key Vault, which supports audits | Key Vault must have soft delete and purge protection, and key rotation must be set up |
| Meets "encrypted at rest using a cloud key management service" with keys explicitly in Key Vault | For PostgreSQL, this must be chosen when the server is created. Later it is possible only by restoring a backup into a new server |

### 2. Microsoft-managed keys (platform default)

Encryption at rest with keys that Azure creates, holds and rotates.

| Pros | Cons |
|---|---|
| Nothing to set up or operate; on by default | We cannot revoke or audit key use ourselves |
| No risk of losing access through our own key mistakes | Weaker answer to an auditor who asks who controls the keys of clinical documents |

### 3. Client-side encryption in the browser

The browser encrypts each file before upload; DocBridge decrypts it to verify and deliver it.

| Pros | Cons |
|---|---|
| Staging never holds plaintext, even for Azure | Key distribution to browsers is a hard problem of its own |
| | The checksum and content checks after upload would need the plaintext, so Imp. AF would decrypt anyway (ADR-010) |
| | Much more complexity for a guarantee the requirement does not ask for |

## Decision

**Option 1: customer-managed keys in Azure Key Vault for staging, the document storage of the DMS and the PostgreSQL server.**

The requirement names a cloud key management service, and the data includes clinical documents and user credentials. With our own keys in Key Vault, we can show an auditor who controls the keys, show every use of them in the Key Vault logs, and make data unreadable by revoking a key. Microsoft-managed keys (option 2) give none of that. Client-side encryption (option 3) solves a problem we do not have and breaks the checks after upload.

Specifics of the decision:

- **Where.** Staging, the document storage of the DMS and the PostgreSQL server each have a key of their own in Key Vault. The three databases share the key of their server.
- **Not covered.** Service Bus, SignalR Service, the storage that the Function apps need for themselves and the Static Web Apps content (ADR-019) keep Microsoft-managed keys: they hold no document content.
- **Access.** The storage accounts and the PostgreSQL server reach their keys through user-assigned Managed Identities that may only use a key to encrypt and decrypt. Our services do not touch these keys. No person has day-to-day rights to use them.
- **Key Vault protection.** Soft delete and purge protection are on, which customer-managed keys need anyway, so a deleted key can be recovered.
- **Rotation.** Keys rotate automatically once a year through a Key Vault rotation policy. Storage and PostgreSQL pick up the new version by themselves only if the address of the key is configured without a version, so Bicep always uses that form (ADR-020). Storage checks for a new version once a day, so the old version stays enabled for at least 24 hours after a rotation.
- **Set at creation.** The PostgreSQL server is created with the customer-managed key from day one (ADR-020).
- **Local development.** The local emulators and databases use no such keys, so real documents are never loaded into them.

We knowingly accept the risk of making data unreadable through a key mistake, which for the PostgreSQL server stops all three services within an hour, and the extra setup for the key vault, identities and rotation.

## Rollout note

The documentation does not say whether the Burstable tier of the dev environment (ADR-006) supports customer-managed keys. Check it at the first deployment. If it does not, dev uses Microsoft-managed keys and holds no real documents.

## Ratified by

