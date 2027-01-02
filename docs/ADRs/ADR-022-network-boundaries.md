# ADR-022: Network boundaries: what is public and what is private

**Status:** Proposed · **Date:** 02.01.2027 · **Related:** Blueprint §3, §5, ADR-003, ADR-004, ADR-005, ADR-006, ADR-008, ADR-013, ADR-015

## Context

The system holds passwords, permissions and clinical documents. Browsers upload and download files directly, so storage needs a public endpoint for that. Service Bus can be private only in the Premium tier. What is public, and what is private?

## Options

| Option | Pros | Cons |
|---|---|---|
| 1. Everything public | No network to set up | One mistake exposes a database; the Gateway can be bypassed |
| **2. Services and databases private, the rest public** | Passwords and permissions have no public address; direct file transfer works | A network to set up and debug; storage and queues depend on identity alone |
| 3. Only the Gateway and the SPA public | Smallest public surface | Files have to pass through our servers; needs Service Bus Premium |

## Decision

**Option 2.** It hides passwords and permissions and keeps the direct upload and download. We accept that storage and queues are protected only by access settings.

**Public**

- **SPA:** anyone, it holds no data
- **Gateway:** anyone, every request is checked (ADR-005)
- **SignalR Service:** clients with a token from DocBridge API
- **Staging:** browsers with a SAS link to upload; DocBridge API and the workers
- **Document storage of the DMS:** browsers with a SAS link to read one document; the DMS Service
- **Service Bus:** DocBridge API, the workers and Event Grid

**Private**

- **Auth Service, DMS Service, DocBridge API:** the Gateway and our own components
- **PostgreSQL:** the services and workers, each only its own database

**Workers** accept no calls. All their outbound traffic goes through our network.

**Rules**

- **Container Apps.** The environment is internal, which cannot be changed later. The ingress of each service is "external", which here means visible to our network; with "internal" the Gateway and Delivery AF would get `404`.
- **Subnets.** One each for the Gateway, the Container Apps environment and the Function apps. Outbound traffic to Service Bus, both storage accounts, SignalR Service and Key Vault is allowed. Private DNS zones resolve the services and PostgreSQL.
- **No keys.** Access with keys and anonymous access are off for Service Bus and both storage accounts. Only Managed Identity and SAS links work.

**Check first:** a function on Flex Consumption receives a Service Bus message and calls a service in the internal environment. Microsoft does not describe this combination as a whole.
