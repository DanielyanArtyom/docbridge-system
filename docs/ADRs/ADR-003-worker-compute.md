# ADR-003: Worker compute

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001, ADR-002, ADR-004, ADR-014, ADR-022 |

## Context

The system runs on Azure (ADR-002). The background work of DocBridge Service is done by workers that react to events:

- Creator AF reads a job from the Jobs queue and creates its tasks.
- Imp. AF reacts to an upload event and verifies the uploaded file.
- Delivery AF takes one task from the Tasks queue and delivers one file (up to 1 GB) to one destination.
- Timer AF runs on a schedule: it fails tasks whose files did not arrive before the upload deadline, re-queues lost work and deletes old staged files.
- Dead-letter AF reads the dead-letter queues and gives every failed message a final status.

Their load comes in bursts, when a batch is submitted, and they are idle between batches. The system is designed for 90,000 deliveries per day, and each worker must run locally with `docker compose`. Delivery AF calls the DMS Service, which has no public address (ADR-022), so the workers need outbound access to our virtual network.

The HTTP services (Auth Service, DMS Service and DocBridge API) are a separate decision (ADR-004).

## Decision required

Where do the workers run?

## Alternatives evaluated

### 1. Azure Functions, Flex Consumption plan

Each worker is a function with a Service Bus or timer trigger; the platform scales instances by queue length.

| Pros | Cons |
|---|---|
| Native Service Bus triggers: no polling or message-pump code of our own | Worker code is tied to the Functions host model more than plain containers would be |
| No upper execution limit (30 min default), so deliveries of files up to 1 GB are not cut off | Scaling from zero can add latency to the first message after an idle period |
| Outbound access to a virtual network, so Delivery AF reaches the DMS Service | The maximum number of instances is set for a whole Function app, not for one function |
| Pay per execution; workers cost almost nothing between batches | A second hosting model next to the HTTP services (ADR-004) to deploy and monitor |
| Runs locally with Azure Functions Core Tools or the Functions container image | |

### 2. Azure Functions, Consumption plan

Same programming model as option 1, on the older serverless plan.

| Pros | Cons |
|---|---|
| Same triggers and the same pay-per-execution model as option 1 | No outbound access to a virtual network, so Delivery AF cannot reach the DMS Service |
| Long track record | Hard 10-minute execution limit: delivering a file of up to 1 GB can exceed it and be cut off |
| | The Linux version is being retired: Microsoft closes it on 30.09.2028 |

### 3. Event-driven Container Apps jobs scaled by KEDA

Each worker is a plain .NET container; a KEDA Service Bus scaler starts job executions when messages arrive.

| Pros | Cons |
|---|---|
| Same hosting model as the HTTP services if they run on Container Apps (ADR-004) | We write the queue consumer ourselves: receiving, lock renewal, completion, error handling |
| Workers are plain .NET containers, portable and identical to `docker compose` | Scaler rules and job settings become ours to tune and operate |
| Can run as long as needed; scale to zero between batches | Each execution starts a new container, so start-up time is paid per job run |

### 4. Azure Functions on Container Apps

The same functions and triggers as in option 1, packed as container images and run in the Container Apps environment of the HTTP services.

| Pros | Cons |
|---|---|
| Same triggers as option 1: no queue consumer of our own, and the scaling rules are generated from the triggers | We build an image with the Functions host for every Function app and keep it patched |
| One hosting model and one network for services and workers (ADR-004) | Replicas are billed for the CPU and memory they hold, not per execution |
| Virtual network access comes with the environment | Workers and HTTP services share one environment, so its limits and failures affect both |

## Decision

**Option 1: Azure Functions on the Flex Consumption plan.**

The workers run on Service Bus and timer triggers, so we write no code to poll queues, renew locks or complete messages; that code would otherwise sit in every worker (option 3). The workers cost almost nothing between batches, which suits bursty load.

Flex Consumption is chosen over the Consumption plan (option 2) because Consumption cannot reach a service inside a virtual network, and its 10-minute limit is too short for a slow delivery of a 1 GB file.

Functions on Container Apps (option 4) are a close second. We prefer Flex Consumption because there are no host images to build and patch, and a burst of file processing stays away from the environment that serves the users. The code is the same in both, so a later move changes only the deployment.

Service Bus triggers have no configurable retry policy, so retries with a delay are our own code (ADR-014).

We knowingly accept that worker code depends on the Functions host model, and that the system has two hosting models: Functions for workers and the platform chosen in ADR-004 for HTTP services. Business logic stays in plain .NET libraries, so moving a worker to a container later means rewriting only its trigger wiring.

## Ratified by

