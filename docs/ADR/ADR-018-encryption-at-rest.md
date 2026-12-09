# ADR-018: Encryption at rest

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 08.12.2026 |
| Related | Blueprint PAS-001 §3 Security, §5 High level design, ADR-002, ADR-006, ADR-008, ADR-012, ADR-017 |

## Context

Files are encrypted at rest using a cloud key management service (§3 Security). Staged files are clinical documents held for up to 30 days after the job completes. The databases hold user credentials (Auth Service) and job metadata such as file names and checksums (ADR-006). Staging storage exists in each DMS region (ADR-017).

All Azure Storage and Azure Database for PostgreSQL data is encrypted at rest by default with keys that Microsoft manages. The question is who controls the keys. Queues and SignalR messages carry only IDs and statuses, never document content (ADR-007, ADR-013).

## Decision required

Which keys encrypt staged files and database data at rest, and who controls them?

## Alternatives evaluated

### 1. Customer-managed keys in Azure Key Vault

Blob Storage and PostgreSQL encrypt with keys that we create and hold in Key Vault; the services reach the keys through Managed Identity.

| Pros | Cons |
|---|---|
| We control the keys: we can rotate, disable or revoke them, which makes all data under a key unreadable at once | If a key is disabled or deleted by mistake, the data becomes unreadable: an outage we cause ourselves |
| Key use is logged in Key Vault, which supports audits | Key Vault must have soft delete and purge protection, and key rotation must be set up |
| Meets "encrypted using a cloud key management service" with keys explicitly in Key Vault | For PostgreSQL, the key must be chosen when the server is created and cannot be added later |

### 2. Microsoft-managed keys (platform default)

Encryption at rest with keys that Azure creates, holds and rotates.

| Pros | Cons |
|---|---|
| Nothing to set up or operate; on by default | We cannot revoke or audit key use ourselves |
| No risk of losing access through our own key mistakes | Weaker answer to an auditor who asks who controls the keys of clinical documents |

### 3. Client-side encryption in the browser

The browser encrypts each file before upload; DocBridge decrypts it before delivery.

| Pros | Cons |
|---|---|
| Staging never holds plaintext, even for Azure | Key distribution to browsers is a hard problem of its own |
| | The checksum and content checks after upload would need the plaintext, so Imp. AF would decrypt anyway (ADR-010) |
| | Much more complexity for a guarantee the requirement does not ask for |

## Decision

**Option 1: customer-managed keys in Azure Key Vault for staging storage and the PostgreSQL databases.**

The requirement names a cloud key management service, and the data includes clinical documents and user credentials. With our own keys in Key Vault, we can show an auditor who controls the keys, show every use of them in the Key Vault logs, and make data unreadable by revoking a key. Microsoft-managed keys (option 2) give none of that. Client-side encryption (option 3) solves a problem we do not have and breaks the checks after upload.

Specifics of the decision:

- **Where.** Every regional staging storage account uses a key from the key vault in its own region (ADR-017). The PostgreSQL servers use a key from the key vault in the central region.
- **Not covered.** Service Bus, SignalR Service and the Static Web Apps content (ADR-019) keep Microsoft-managed keys: they hold no document content.
- **Access.** Each service reaches its key through a user-assigned Managed Identity that may only wrap and unwrap keys. No person has day-to-day rights to use the keys.
- **Key Vault protection.** Soft delete and purge protection are on, which Azure requires for customer-managed keys anyway, so a deleted key can be recovered.
- **Rotation.** Keys rotate automatically once a year through a Key Vault rotation policy. Storage and PostgreSQL pick up the new key version automatically.
- **Set at creation.** PostgreSQL servers are created with the customer-managed key from day one (ADR-020), because it cannot be added later.

We knowingly accept the risk of making data unreadable through a key mistake, and the extra setup for key vaults, identities and rotation.

## Ratified by

