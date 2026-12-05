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
| [ADR-003](./ADR-003-compute-model.md) | Compute model | Proposed |
