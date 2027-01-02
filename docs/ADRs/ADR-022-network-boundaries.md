# ADR-022: Network boundaries: what is public and what is private

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 02.01.2027 |
| Related | Blueprint PAS-001 §3 Security, §5 High level design, ADR-001, ADR-003, ADR-004, ADR-005, ADR-006, ADR-008, ADR-013, ADR-014, ADR-015, ADR-018 |

## Context

The system holds passwords, team membership and clinical documents. Every service checks its callers (ADR-005), but a component that the internet cannot reach is one that nobody can probe.

Some components must be reachable from the browser: the SPA, the Gateway, the status channel (ADR-013), staging, to which files of up to 1 GB are uploaded directly (ADR-008), and the document storage of the DMS, from which they are downloaded directly (ADR-015).

Others are used only by our own components: the three HTTP services behind the Gateway, their databases and the queues. The workers run on Azure Functions (ADR-003). They receive no calls from outside, but they call the DMS Service, the databases, staging and the queues.

The platform sets two limits. When public access to a storage account is switched off, a browser on the internet cannot reach it even with a valid SAS link. Service Bus in the Standard tier has no private endpoints; only the Premium tier has them.

## Decision required

Which components have a public endpoint, and which can be reached only from inside our virtual network?

## Alternatives evaluated

### 1. Everything has a public endpoint

Every component is reachable from the internet and relies only on tokens, Managed Identity and SAS links.

| Pros | Cons |
|---|---|
| No virtual network, private DNS or subnets to set up | One mistake in access settings exposes a database or a service to the internet |
| Cheaper tiers are enough, including a managed Gateway | The services can be called past the Gateway, so its rate limits can be bypassed |

### 2. Services and databases are private, the rest is public

The three services and the databases are reachable only from our virtual network. Staging, the document storage of the DMS, queues and the status channel keep public endpoints and are protected by identity.

| Pros | Cons |
|---|---|
| Passwords and permissions have no public address | A virtual network, subnets and private DNS to set up and debug |
| The Gateway cannot be bypassed from the internet | The Gateway must be able to reach into the network, which limits the choice in ADR-005 |
| The browser uploads and downloads files directly, and Service Bus Standard is enough | Queues, staging and the document storage depend on identity alone |

### 3. Everything except the Gateway and the SPA is private

Staging, the document storage of the DMS and queues get private endpoints too.

| Pros | Cons |
|---|---|
| Smallest public surface | The browser cannot reach the files, so up to 1 GB per file has to pass through our servers, which ADR-008 and ADR-015 reject |
| | Service Bus needs the Premium tier, although its messages carry only IDs |

## Decision

**Option 2: the services and the databases are private, the rest is public and protected by identity.**

It hides everything that holds passwords and permissions, and it keeps the direct upload and download in the browser. Option 1 lets a caller go around the Gateway. Option 3 breaks the direct transfer of files and pays for Service Bus Premium to hide messages that contain only IDs.

| Component | Placement | Who can use it |
|---|---|---|
| Static Web Apps (SPA) | Public | Anyone; it holds no data |
| Gateway (ADR-005) | Public entry, access to the network | Anyone; every request is checked (ADR-005) |
| SignalR Service | Public | Clients with a token issued by DocBridge API (ADR-013) |
| Azure Blob (staging) | Public | Browsers with a short-lived SAS link for an upload; DocBridge API and the workers through Managed Identity |
| Service Bus queues | Public | DocBridge API, the workers and Event Grid through Managed Identity |
| Azure Functions (workers) | No calls from outside; outbound access to the network | Nobody calls them |
| Auth Service, DMS Service, DocBridge API | Private | The Gateway and our own components |
| PostgreSQL | Private | The services and the workers, each only its own database (ADR-006) |
| Azure Blob (DMS documents) | Public | Browsers with a SAS link to read one document, valid for 120 seconds (ADR-015); the DMS Service through Managed Identity |

Specifics of the decision:

- **Container Apps.** The environment is internal, so it has no public address. Each service has its ingress set to "external", which in an internal environment means "visible to our virtual network". With "internal" ingress, only apps of the same environment could call it, and the Gateway and Delivery AF would get 404. The type of an environment cannot be changed later.
- **Workers.** The Function apps (ADR-007) are connected to the virtual network, and all their outbound traffic goes through it. This is how Delivery AF reaches the DMS Service and how the workers reach the DocBridge database. On the general diagram the workers stand outside the private network because nothing inside it calls them.
- **Subnets.** The Gateway, the Container Apps environment and the Function apps each need a subnet of their own. The network rules must allow outbound traffic to Service Bus, staging, the document storage of the DMS, SignalR Service and Key Vault.
- **Names.** Private DNS zones resolve the addresses of the services and of PostgreSQL inside the network.
- **No keys.** Access with keys is switched off for Service Bus, staging and the document storage of the DMS, so a leaked connection string opens nothing. Only Managed Identity and SAS links signed through it work. Anonymous access to blobs is switched off as well.

We knowingly accept that queues, staging and the delivered documents can be reached from the internet and depend on correct access settings, and that a virtual network makes deployment and debugging harder.

## Rollout note

Microsoft describes each connection separately, but not this combination as a whole. Verify it in the first deployment, before the pipeline is built: a function on Flex Consumption receives a message from Service Bus and calls a service in the internal Container Apps environment.

## Ratified by
