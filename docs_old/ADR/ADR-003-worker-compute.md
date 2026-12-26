# ADR-003: Worker compute

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 05.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001, ADR-002, ADR-004 |

## Context

DocBridge runs on Azure (ADR-002). Its background work is done by workers that react to events:

- Creator AF reads a job from the Jobs queue and creates its tasks.
- Imp. AF reacts to an upload event and verifies the uploaded file.
- Delivery AF takes one task from the Tasks queue and delivers one file (up to 1 GB) to one destination.
- Timer AF runs on a schedule and fails tasks whose files did not arrive before the upload deadline.

Their load comes in bursts, when a batch is submitted, and they are idle between batches. The system must sustain 90,000 deliveries per day, and each worker must run locally with `docker compose`.

The HTTP services (Auth Service and DocBridge API) are a separate decision (ADR-004). The DMS Service is the client's existing platform and is outside this decision.

## Decision required

Where do the workers run?

## Alternatives evaluated

### 1. Azure Functions, Flex Consumption plan

Each worker is a function with a Service Bus or timer trigger; the platform scales instances by queue length.

| Pros | Cons |
|---|---|
| Native Service Bus triggers: no polling or message-pump code of our own | Worker code is tied to the Functions host model more than plain containers would be |
| No upper execution limit (30 min default), so deliveries of files up to 1 GB are not cut off | Scaling from zero can add latency to the first message after an idle period |
| Pay per execution; workers cost almost nothing between batches | A second hosting model next to the HTTP services (ADR-004) to deploy and monitor |
| Runs locally with Azure Functions Core Tools or the Functions container image | |

### 2. Azure Functions, Consumption plan

Same programming model as option 1, on the older serverless plan.

| Pros | Cons |
|---|---|
| Same triggers and the same pay-per-execution model as option 1 | Hard 10-minute execution limit: delivering a file of up to 1 GB can exceed it and be cut off |
| Long track record | Fewer networking options than Flex Consumption |

### 3. Event-driven Container Apps jobs scaled by KEDA

Each worker is a plain .NET container; a KEDA Service Bus scaler starts job executions when messages arrive.

| Pros | Cons |
|---|---|
| Same hosting model as the HTTP services if they run on Container Apps (ADR-004) | We write the queue consumer ourselves: receiving, lock renewal, completion, error handling |
| Workers are plain .NET containers, portable and identical to `docker compose` | Scaler rules and job settings become ours to tune and operate |
| Can run as long as needed; scale to zero between batches | Each execution starts a new container, so start-up time is paid per job run |

## Decision

**Option 1: Azure Functions on the Flex Consumption plan.**

The workers run on Service Bus and timer triggers, so we write no code to poll queues, renew locks or complete messages; that code would otherwise sit in every worker (option 3). The workers cost almost nothing between batches, which suits bursty load.

Flex Consumption is chosen over the Consumption plan (option 2) because delivering a file of up to 1 GB can exceed the 10-minute limit of Consumption.

We knowingly accept that worker code depends on the Functions host model, and that the system has two hosting models: Functions for workers and the platform chosen in ADR-004 for HTTP services. Business logic stays in plain .NET libraries, so moving a worker to a container later means rewriting only its trigger wiring.

## Ratified by

