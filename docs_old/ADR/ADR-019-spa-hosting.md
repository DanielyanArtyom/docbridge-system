# ADR-019: Hosting the web client (SPA)

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 08.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-002, ADR-005, ADR-008, ADR-020 |

## Context

The client is a single-page application: static HTML, JavaScript and CSS. Blueprint §5 serves it through Azure CDN, updated after CI/CD, and the current schema feeds the CDN from Azure Blob, the same storage that holds staged clinical documents.

The SPA calls the API through API Management (ADR-005), uploads and downloads files directly to and from staging storage (ADR-008), and receives status updates from SignalR Service (ADR-013). It is served to users of hospitals and biotech companies; the availability target is 99.9% and deployment must be fully automated (§3).

Microsoft is retiring the classic Azure CDN offerings in favour of Azure Front Door.

## Decision required

Where are the SPA's static files hosted and how are they served to browsers?

## Alternatives evaluated

### 1. Azure Static Web Apps

A managed service for static sites: global distribution, HTTPS, custom domains and deployment from CI/CD.

| Pros | Cons |
|---|---|
| Built for exactly this: static files served from a global network, with nothing to assemble | Less control over caching and edge rules than Front Door |
| Separate from staging storage by design | Its built-in API features are not used: our API stays behind API Management |
| Deploys from GitHub Actions in one step (ADR-020) | |
| Custom domain and managed TLS certificate included | |

### 2. Storage static website behind Azure Front Door

The SPA is stored in a storage account's static website and served through Front Door.

| Pros | Cons |
|---|---|
| Full control over caching, routing and an optional web application firewall | Three pieces to set up and run (storage account, Front Door profile, rules) for a handful of static files |
| Front Door is the current Microsoft CDN product | Front Door's base fee is high for serving one small SPA |

### 3. Azure CDN in front of Blob Storage, as in the Blueprint

A classic Azure CDN profile in front of a storage account.

| Pros | Cons |
|---|---|
| Matches the current Blueprint | Classic Azure CDN is being retired, so it would have to be migrated later |
| | In the current schema the origin is the staging storage, which mixes public static files with confidential documents |

### 4. Serve the SPA from DocBridge API

DocBridge API's container also serves the static files.

| Pros | Cons |
|---|---|
| No extra service | Static traffic goes through API Management and the API replicas, which exist for API calls |
| | A front-end change requires a back-end deployment |

## Decision

**Option 1: Azure Static Web Apps, in its own resource, separate from staging storage.**

Static Web Apps does the whole job, global delivery, TLS, a custom domain and deployment, with nothing to assemble. Front Door (option 2) gives control we do not need at a higher cost. Classic Azure CDN (option 3) is being retired, and serving from the API (option 4) loads the wrong component.

Specifics of the decision:

- **No shared storage.** The SPA's files never share storage with staged documents. The schema's Blob → CDN link is removed.
- **Deployment.** The pipeline (ADR-020) builds the SPA and deploys it to Static Web Apps. No other component has write access to it.
- **Plan.** The Standard plan, for the SLA and custom domains.
- **API calls.** The SPA calls API Management on its own domain; API Management's CORS policy allows only the SPA's origin (ADR-005). Staging storage allows cross-origin uploads only from the same origin (ADR-008).
- **Security headers.** A Content-Security-Policy and the other security headers are set in the Static Web Apps configuration. They limit scripts to the SPA's own origin and connections to the API, storage and SignalR endpoints.

We knowingly accept less control over edge caching than Front Door would give.

## Ratified by

