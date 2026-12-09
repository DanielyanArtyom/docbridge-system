# ADR-002: Cloud platform

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 05.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001 |

## Context

The client's existing DMS already runs on .NET. DocBridge is built on the same stack, so that the client's team works with one language, one set of libraries and one way of building, testing and deploying across both systems, and does not have to support a second stack (see ADR-001).

The design needs queues (jobs, tasks, upload events, dead-letter), event-driven serverless workers, a blob store with direct client uploads through pre-signed URLs and encryption at rest, a secrets manager, a CDN for the SPA, and a real-time channel for status updates.

Two requirements shape the choice. No secrets may appear in source code: they are injected at runtime through environment variables or a secrets manager (see ADR-001). All services must run locally with `docker compose` against emulated or dev cloud resources.

## Decision required

On which cloud platform do we build and run DocBridge?

## Alternatives evaluated

### 1. Azure

Azure Functions, Service Bus, Blob Storage, Key Vault, CDN and a managed gateway.

| Pros | Cons |
|---|---|
| Keeps DocBridge on the same .NET stack as the existing DMS: first-party .NET support, with official .NET SDKs and tooling for Functions, Service Bus, Blob and Key Vault, so there is less glue code and development is faster | Vendor lock-in in the integration layer: queues, functions, storage |
| Managed Identity lets services reach Key Vault, Blob and Service Bus without stored keys, which supports the requirement of no secrets in source code | Locally Managed Identity and Microsoft Entra ID are not available in the emulators, so local runs use connection strings from environment variables |
| Emulators for local development: Azurite for Blob (with SAS support) and the Service Bus emulator, both as Docker images | The Service Bus emulator has gaps: partitioned entities are not supported and it has no SLA, so it is used for development only |

### 2. AWS

Lambda, SQS, S3, Secrets Manager, CloudFront and API Gateway.

| Pros | Cons |
|---|---|
| Widest ecosystem and the most documentation and examples | .NET is supported, but it is not the primary path; SDKs and tooling are less seamless than Azure's for a .NET stack |
| Mature building blocks for the same design: SQS, S3 pre-signed URLs, Lambda | Local emulation needs a third-party tool such as LocalStack |

### 3. Google Cloud

Cloud Run / Cloud Functions, Pub/Sub, Cloud Storage, Secret Manager, Cloud CDN.

| Pros | Cons |
|---|---|
| Strong managed container platform (Cloud Run) | Smallest fit for a .NET stack among the three; fewer first-party .NET examples for this design |
| Pub/Sub and Cloud Storage cover the queue and blob needs | Local emulation of the pieces we need is less established |

## Decision

**Option 1: Azure.**

The DMS already runs on .NET, and we do not want to move away from that stack. Azure is the platform where .NET is a first-party citizen: Microsoft builds both, so the platform stays aligned with the stack the client already uses. Choosing Azure keeps DocBridge on the same stack as the DMS instead of pulling it toward tooling built around other languages.

Functions, Service Bus, Blob and Key Vault all come with official .NET SDKs and tooling, which means less integration glue code and faster development. Development time and integration effort are the main cost for this project, and that is what makes Azure the cheaper choice here.

Managed Identity lets services reach Key Vault, Blob and Service Bus without stored keys, which supports the requirement that no secrets appear in source code. For local development, Azurite and the Service Bus emulator run in `docker compose`; locally, connection strings come from environment variables.

We knowingly accept vendor lock-in. Business logic stays portable .NET code; the lock-in sits mostly in the queue, function and storage integrations.

## Ratified by
Artyom Danielyan
