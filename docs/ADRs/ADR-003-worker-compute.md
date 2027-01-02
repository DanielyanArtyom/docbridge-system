# ADR-003: Worker compute

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §5, ADR-002, ADR-004, ADR-014, ADR-022

## Context

Five workers (Creator, Imp., Delivery, Timer and Dead-letter AF) get work in bursts and are idle in between. Delivery AF moves files of up to 1 GB to the DMS Service, which has no public address. Where do the workers run?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Azure Functions, Flex Consumption** | Ready Service Bus and timer triggers; access to our network; long runs; pay per execution | Tied to the Functions host; a cold start after idle time |
| 2. Azure Functions, Consumption | Same triggers and price model | No access to our network; 10-minute limit; the Linux version closes on 30.09.2028 |
| 3. Container Apps jobs with KEDA | Plain containers, same hosting as the services | We write the queue consumer ourselves; a new container per run |
| 4. Azure Functions on Container Apps | Same triggers, one hosting model | We build and patch host images; shares limits and failures with the services |

## Decision

**Option 1.** It needs no queue code of our own, reaches the private DMS Service and costs almost nothing between batches. We accept a second hosting model next to Container Apps.

- Logic stays in plain .NET libraries, so moving a worker to a container changes only its trigger.
- Service Bus triggers have no configurable retry policy, so delayed retries are our own code (ADR-014).
