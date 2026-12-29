# ADR-019: Hosting the web client (SPA)

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-002, ADR-005, ADR-008, ADR-013, ADR-020, ADR-022 |

## Context

The client is a single-page application: static HTML, JavaScript and CSS. One app serves both users and administrators (Blueprint §5). The files are public and hold no data.

The SPA calls the services through the Gateway (ADR-005), uploads and downloads files directly to and from staging storage (ADR-008), and receives status updates from SignalR Service (ADR-013). The design target for availability is 99.9%, and deployment must be fully automated (§3).

The classic Azure CDN is not an option: since 15.08.2025 no new profile can be created, and the service ends on 30.09.2027. Its replacement is Azure Front Door.

## Decision required

Where are the SPA's static files hosted and how are they served to browsers?

## Alternatives evaluated

### 1. Azure Static Web Apps

A managed service for static sites: global distribution, HTTPS, custom domains and deployment from CI/CD.

| Pros | Cons |
|---|---|
| Built for exactly this: static files served from a global network, with nothing to assemble | Less control over caching and edge rules than Front Door |
| Separate from staging storage by design | Its built-in API features are not used: our services stay behind the Gateway |
| Deploys from GitHub Actions in one step (ADR-020) | |
| Custom domain and managed TLS certificate included | |

### 2. Storage static website behind Azure Front Door

The SPA is stored in a storage account's static website and served through Front Door.

| Pros | Cons |
|---|---|
| Full control over caching, routing and an optional web application firewall | Three pieces to set up and run (storage account, Front Door profile, rules) for a handful of static files |
| Front Door is the current Microsoft CDN product | Front Door has a base fee of its own, for serving one small SPA |

### 3. Serve the SPA from DocBridge API

DocBridge API's container also serves the static files.

| Pros | Cons |
|---|---|
| No extra service | Static traffic goes through the Gateway and the API replicas, which exist for API calls |
| | A front-end change requires a back-end deployment |

## Decision

**Option 1: Azure Static Web Apps, in its own resource, separate from staging storage.**

Static Web Apps does the whole job, global delivery, TLS, a custom domain and deployment, with nothing to assemble. Front Door (option 2) gives control we do not need at a higher cost. Serving from the API (option 3) loads the wrong component.

Specifics of the decision:

- **No shared storage.** The SPA's files never share storage with staged documents.
- **Deployment.** The pipeline (ADR-020) builds the SPA and deploys it to Static Web Apps. No other component has write access to it.
- **Plan.** Production uses the Standard plan, about $9 per month, for its SLA of 99.95%. The Free plan has no SLA.
- **API calls.** The Gateway has its own address, and its CORS rules allow only the SPA's origin (ADR-005). Staging storage allows cross-origin uploads only from the same origin (ADR-008).
- **Security headers.** A Content-Security-Policy and the other security headers are set in the Static Web Apps configuration. They limit scripts to the SPA's own origin and connections to the Gateway, staging and SignalR Service.

We knowingly accept less control over edge caching than Front Door would give.

## Ratified by

