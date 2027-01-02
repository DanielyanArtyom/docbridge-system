# ADR-004: Hosting for the HTTP services

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §5, ADR-001, ADR-002, ADR-005, ADR-021, ADR-022

## Context

Auth Service, DMS Service and DocBridge API serve 200 concurrent users with a target of 99.9% availability. Requests must be spread over healthy instances. The team is small. Where do the services run?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Azure Container Apps** | Load balancing, scaling, health probes and rolling updates built in; same containers as locally | Balancing cannot be tuned; a request is limited to 240 seconds |
| 2. Azure App Service | Mature, built-in balancing | Coarser scaling; containers are a secondary path |
| 3. AKS | Full control | We operate a Kubernetes cluster for three services |
| 4. VM Scale Set with a load balancer | Fewest layers | Deployment, updates and recovery are built by hand |

## Decision

**Option 1: Container Apps.** It gives balancing and scaling with nothing to operate. We accept the 240-second limit: a 1 GB file must reach the DMS at 4.2 MB/s or faster (ADR-021).

- Each service keeps at least two replicas, billed even when idle.
- The Gateway picks the service, the ingress of Container Apps picks the replica.
- The environment is internal, so the services have no public address (ADR-022).
