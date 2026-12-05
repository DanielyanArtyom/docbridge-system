# ADR-003: Compute model

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 05.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001, ADR-002 |

## Context

DocBridge has two kinds of code to run on Azure (ADR-002).

- **Workers** react to events: Creator AF reads a job from the Jobs queue, Imp. AF reacts to an upload event, Delivery AF takes one task from the Tasks queue and delivers one file (up to 1 GB), Timer AF runs on a schedule. Their load comes in bursts, when a batch is submitted, and they are idle between batches.
- **HTTP services** answer client requests: Auth Service and DocBridge API. They must scale to 200 concurrent users, stay available at 99.9%, and run locally with `docker compose`.

The DMS Service is the client's existing platform and is outside this decision.

Traffic enters through a Gateway, which picks the service for a request. A Load Balancer then picks the instance of that service, because the services scale out to several instances. We want to manage instances and balancing ourselves, so the Load Balancer is a separate component that we configure.

## Decision required

Where does each kind of code run, and what hosts the instances behind the Load Balancer?

## Alternatives evaluated

### 1. Workers on Azure Functions (Flex Consumption), HTTP services as containers on AKS behind an Azure Load Balancer

| Pros | Cons |
|---|---|
| Functions have native Service Bus triggers: no polling or message-pump code of our own | Functions run on Azure's host model, so worker code is tied to it more than plain containers would be |
| Flex Consumption has no upper execution limit (30 min default), so deliveries of files up to 1 GB are not cut off | Scaling from zero can add latency to the first message after an idle period |
| Pay per execution; workers cost almost nothing between batches | Two hosting models to deploy and monitor: Functions and AKS |
| AKS runs the same containers as `docker compose` locally | Operating a Kubernetes cluster: node pools, upgrades, networking |
| A service of type LoadBalancer creates the Azure Load Balancer for us; scaling, rolling updates and health checks come with Kubernetes | |
| Instances and balancing are under our control | |

### 2. Workers on Azure Functions (Flex Consumption), HTTP services on a VM Scale Set behind an Azure Load Balancer

| Pros | Cons |
|---|---|
| Fewest layers between us and the machines: it is easy to see how the load balancer and the set of VMs work | Container orchestration, rolling updates, replacing unhealthy instances and deployment are built by hand |
| Azure Load Balancer fits it directly | Adding a new service means more hand-made setup each time |
| Same worker benefits as option 1 | Running containers on VMs diverges from the local `docker compose` setup |

### 3. Workers on Azure Functions (Flex Consumption), HTTP services on Container Apps (or App Service)

| Pros | Cons |
|---|---|
| Least operational effort: no cluster or VMs to run | Load balancing between instances is built into the platform and cannot be managed or replaced by our own Azure Load Balancer |
| Scaling from zero and per-use pricing | Contradicts the goal of managing instances and balancing ourselves |
| Containers match `docker compose` locally | Less control over networking and instance behaviour |

### 4. Workers as containers scaled by KEDA, HTTP services on AKS

| Pros | Cons |
|---|---|
| One hosting model for everything: all code is containers on AKS | We write the queue consumer ourselves: polling, lock renewal, error handling |
| Workers are plain .NET services, portable and easy to run locally | KEDA scaling and its configuration become ours to operate |
| Workers can run as long as needed | Workers keep at least minimum replicas running and cost money between batches |

## Decision

**Option 1: Azure Functions (Flex Consumption) for the workers, AKS with an Azure Load Balancer for the HTTP services.**

The workers run on Service Bus triggers, so we write no code to poll queues. Flex Consumption is chosen over the Consumption plan because delivering a file of up to 1 GB can exceed the 10-minute limit of Consumption. The workers cost almost nothing between batches, which suits bursty load.

Auth Service and DocBridge API run as containers on AKS, which matches the local `docker compose` setup. The Gateway picks the service, and an Azure Load Balancer in front of each service picks the instance. We chose AKS over a VM Scale Set because AKS provides orchestration, rolling updates and health checks that a VM Scale Set would make us build by hand. Container Apps and App Service are rejected because their load balancing is built in and cannot be managed by us.

We knowingly accept the operational cost of a Kubernetes cluster (node pools, upgrades, networking) and two hosting models, Functions and AKS.

## Ratified by

