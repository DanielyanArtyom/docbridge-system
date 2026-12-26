# Architecture Decision Records

Each ADR records one architectural decision: the context, the alternatives we weighed, what we chose and why.
The ADR template is kept locally in `.research/ADR-000-template.md` (not tracked in git).

## Conventions

- File name: `ADR-NNN-short-slug.md`, numbering is sequential and never reused.
- An ADR is not edited after it is Accepted. If the decision changes, write a new ADR and mark the old one `Superseded by ADR-NNN`.
- Write an ADR only when the decision is hard to reverse, would surprise a future reader, and had real alternatives.
- Every ADR has at least two alternatives, each with honest pros and cons.

## Index

| ADR | Title | Status |
|---|---|---|
| [ADR-001](./ADR-001-microservice-architecture.md) | Service decomposition: microservices vs. a single application | Proposed |
| [ADR-002](./ADR-002-cloud-platform.md) | Cloud platform | Proposed |
| [ADR-003](./ADR-003-worker-compute.md) | Worker compute | Proposed |
| [ADR-004](./ADR-004-http-services-hosting.md) | Hosting for the HTTP services | Proposed |
| [ADR-005](./ADR-005-api-gateway.md) | API gateway | Proposed |
| [ADR-006](./ADR-006-service-storage.md) | Storage for each service | Proposed |
| [ADR-007](./ADR-007-asynchronous-delivery.md) | From submission to deliveries | Proposed |
| [ADR-008](./ADR-008-direct-upload-submit-first.md) | How files reach staging: direct upload after submission | Proposed |
| [ADR-009](./ADR-009-task-lifecycle.md) | Task lifecycle and the race between Creator AF and Imp. AF | Proposed |
| [ADR-010](./ADR-010-file-integrity.md) | File integrity: checksum from browser to destination | Proposed |
| [ADR-011](./ADR-011-scheduled-work.md) | Scheduled work: upload deadline, re-queueing and staging retention | Proposed |
| [ADR-012](./ADR-012-file-deletion.md) | Deleting a file everywhere | Proposed |
| [ADR-013](./ADR-013-real-time-status.md) | Real-time status updates | Proposed |
| [ADR-014](./ADR-014-retry-and-dead-letter.md) | Retries and dead-letter handling | Proposed |
| [ADR-015](./ADR-015-direct-download.md) | File download directly from storage | Proposed |
| [ADR-016](./ADR-016-dms-identity.md) | DocBridge users and their identity in the DMS | Proposed |
| [ADR-017](./ADR-017-regions-and-data-residency.md) | Regions and data residency | Proposed |
| [ADR-018](./ADR-018-encryption-at-rest.md) | Encryption at rest | Proposed |
| [ADR-019](./ADR-019-spa-hosting.md) | Hosting the web client (SPA) | Proposed |
| [ADR-020](./ADR-020-infrastructure-as-code-and-ci-cd.md) | Infrastructure as code and CI/CD | Proposed |
