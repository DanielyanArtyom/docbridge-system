# ADR-019: Hosting the web client (SPA)

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §5, ADR-005, ADR-008, ADR-020

## Context

The SPA is static HTML, JavaScript and CSS without any data. The classic Azure CDN is closed for new profiles. Where are the files hosted?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Azure Static Web Apps** | Global delivery, HTTPS and a custom domain included; one-step deployment | Less control over caching |
| 2. Storage behind Azure Front Door | Full control over caching and routing | Three parts to run and a base fee for one small SPA |
| 3. DocBridge API serves the files | No extra service | Loads the API; a change of the client redeploys the server |

## Decision

**Option 1.** It does the whole job with nothing to assemble. We accept less control over caching.

- The SPA never shares storage with documents.
- Prod uses the Standard plan: about $9 per month, SLA 99.95%.
- The Gateway and staging accept cross-origin requests only from the SPA.
- A Content-Security-Policy limits scripts to our own origin and connections to the Gateway, staging and SignalR Service.
