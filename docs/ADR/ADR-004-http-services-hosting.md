# ADR-004: Hosting for the HTTP services

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 07.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001, ADR-002, ADR-003 |

## Context

DocBridge runs on Azure (ADR-002). Two of its services answer client HTTP requests: Auth Service and DocBridge API (ADR-001). Workers are a separate decision (ADR-003).

The HTTP services must scale to 200 concurrent users, stay available at 99.9%, and run locally with `docker compose`. They scale out to several instances, so traffic for a service has to be spread across its instances, and an unhealthy instance must stop receiving traffic.

Traffic enters through a Gateway, which picks the service for a request. Something then has to pick the instance of that service. Blueprint §5 shows this as a separate Azure Load Balancer, but nothing in the requirements asks us to run the balancing ourselves: we only need it to work.

The team is small and builds a new system from scratch; every piece of infrastructure we operate takes time away from the product.

## Decision required

Where do Auth Service and DocBridge API run, and what spreads traffic across their instances?

## Alternatives evaluated

### 1. Azure Container Apps

Each service is a container app with built-in ingress; the platform spreads requests across replicas and scales them by HTTP load.

| Pros | Cons |
|---|---|
| Load balancing across replicas is built in: no load balancer to create, configure or monitor | Balancing is managed by the platform: we cannot tune its algorithm or replace it |
| Runs the same containers as `docker compose` locally | Less control over nodes and networking than AKS |
| Scaling by concurrent HTTP requests, health probes, and rolling updates through revisions come with the platform | Scaling from zero adds latency, so the HTTP services keep a minimum number of replicas running and are billed for them |
| No cluster or VMs to run: no node pools, upgrades or Kubernetes knowledge needed | |
| Managed Identity for Key Vault, Blob and Service Bus, as on the rest of the platform (ADR-002) | |

### 2. Azure App Service (Web App for Containers)

Each service is a web app on an App Service plan; the platform balances requests across plan instances.

| Pros | Cons |
|---|---|
| Built-in load balancing, health checks and deployment slots | Scaling is per plan instance with autoscale rules, coarser than per-request scaling |
| Mature, well documented, first-party .NET hosting | Plan instances are billed while they run, even when idle |
| No cluster or VMs to run | Container hosting is a secondary path on App Service; local `docker compose` and the cloud setup drift more easily |

### 3. AKS behind an Azure Load Balancer

Each service is a Kubernetes deployment; a service of type LoadBalancer creates an Azure Load Balancer in front of its pods.

| Pros | Cons |
|---|---|
| Full control over instances, networking and balancing | We operate a Kubernetes cluster: node pools, upgrades, networking, ingress |
| Same containers as `docker compose` locally | Needs Kubernetes knowledge on the team for a system with only two HTTP services |
| Orchestration, rolling updates and health checks come with Kubernetes | Nodes are billed around the clock, even when load is low |

### 4. VM Scale Set behind an Azure Load Balancer

Services run as containers on VMs in a scale set; an Azure Load Balancer spreads traffic across the VMs.

| Pros | Cons |
|---|---|
| Fewest layers between us and the machines | Container orchestration, rolling updates, replacing unhealthy instances and deployment are built by hand |
| Azure Load Balancer fits it directly | Running containers on VMs diverges from the local `docker compose` setup |
| | Adding a new service means more hand-made setup each time |

## Decision

**Option 1: Azure Container Apps.**

Nothing in the requirements asks us to manage load balancing ourselves; we need traffic spread across healthy instances and the service to scale with load. Container Apps does both out of the box: its ingress balances requests across replicas, takes unhealthy replicas out through health probes, and scales replicas by concurrent HTTP requests. There is no separate load balancer to set up, and no cluster or VMs to operate.

AKS (option 3) gives the same result at the cost of running a Kubernetes cluster, which is more infrastructure than two HTTP services justify. A VM Scale Set (option 4) makes us build orchestration and deployment by hand. App Service (option 2) is a close second, but its scaling is coarser and its container path matches the local `docker compose` setup less closely than Container Apps.

Auth Service and DocBridge API keep at least two replicas each, so there is no scale-from-zero latency and one failing replica does not take the service down. The Gateway picks the service; Container Apps ingress picks the replica. The separate Azure Load Balancer in Blueprint §5 is replaced by this built-in ingress.

We knowingly accept that load balancing is managed by the platform and cannot be tuned or replaced, and that the minimum replicas are billed even when idle.

## Ratified by

