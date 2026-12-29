# ADR-002: Cloud platform

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001 |

## Context

We build all three services ourselves: Auth Service, DMS Service and DocBridge Service (ADR-001). The team writes .NET, so all of them share one language, one set of libraries and one way of building, testing and deploying. The cloud platform has to fit that stack.

The design needs queues (jobs, tasks, upload events, dead-letter), event-driven serverless workers, a blob store with direct client uploads through pre-signed URLs and encryption at rest, a secrets manager, hosting for the static files of the SPA, and a real-time channel for status updates.

Two requirements shape the choice. No secrets may appear in source code: they are injected at runtime through environment variables or a secrets manager (Blueprint §3). All services must run locally with `docker compose` against emulated or dev cloud resources.

## Decision required

On which cloud platform do we build and run the system?

## Alternatives evaluated

### 1. Azure

Azure Functions, Service Bus, Blob Storage, Key Vault, static web hosting and a managed gateway.

| Pros | Cons |
|---|---|
| Fits the stack of the team: first-party .NET support, with official .NET SDKs and tooling for Functions, Service Bus, Blob and Key Vault, so there is less glue code and development is faster | Vendor lock-in in the integration layer: queues, functions, storage |
| Managed Identity lets services reach Key Vault, Blob and Service Bus without stored keys, which supports the requirement of no secrets in source code | Locally Managed Identity and Microsoft Entra ID are not available in the emulators, so local runs use connection strings from environment variables |
| Emulators for local development, all as Docker images: Azurite for Blob, the Service Bus emulator and the SignalR emulator | The emulators have gaps. The Service Bus emulator loses its messages on restart, keeps a message for 1 hour at most and needs a SQL Server container. Azurite does not check permissions and raises no upload events |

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

The team writes .NET, and we do not want to spend time on a second stack. Azure is the platform where .NET is a first-party citizen: Microsoft builds both. AWS and Google Cloud can run the same design, but their tooling is built around other languages first.

Functions, Service Bus, Blob and Key Vault all come with official .NET SDKs and tooling, which means less integration glue code and faster development. Development time and integration effort are the main cost for this project, and that is what makes Azure the cheaper choice here.

Managed Identity lets services reach Key Vault, Blob and Service Bus without stored keys, which supports the requirement that no secrets appear in source code. For local development, the emulators run in `docker compose`, and connection strings come from environment variables. The Event Grid event that tells us a file has arrived has no local counterpart and is replaced in development (ADR-008).

We knowingly accept that permissions can be tested only in the dev cloud environment. We also accept vendor lock-in. Business logic stays portable .NET code; the lock-in sits mostly in the queue, function and storage integrations.

## Ratified by
