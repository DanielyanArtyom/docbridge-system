# ADR-005: API gateway

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 07.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, ADR-001, ADR-002, ADR-004 |

## Context

The client (SPA) calls two HTTP services: Auth Service and DocBridge API (ADR-001). Both run on Azure Container Apps, whose ingress spreads requests across the replicas of a service (ADR-004). Blueprint §5 puts a Gateway in front of them as the single public entry point for all API requests.

The Gateway decides which service gets a request. Two roles are kept apart: the Gateway picks the service, Container Apps ingress picks the replica.

Every API endpoint must reject unauthenticated requests (§3 Security). Auth Service is the only service that holds the JWT signing key; every other component verifies tokens with the public key only (ADR-001). Users are created by an administrator, so there is no public sign-up (ADR-016). Login is the only endpoint where a user without a token sends a password, which makes it the target for password guessing. Refreshing a session relies on the refresh cookie, and the signing keys are public.

The SPA also calls the DMS Service through the Gateway: to browse teams, binders and folders (US-1) and from its admin section. The DMS routes that only DocBridge API, Auth Service and the workers use are not published.

File bytes do not pass through the Gateway: the client uploads files straight to Blob Storage with pre-signed URLs and downloads them directly from storage (§5, JS-7). The Gateway carries only small JSON requests for 200 concurrent users, and it must meet the 99.9% availability target.

The real-time status channel (Web Socket API) and the SPA's static files (Azure CDN) are separate decisions and outside this one.

## Decision required

Which component is the Gateway: the single public entry point that routes requests to Auth Service or DocBridge API and rejects unauthenticated requests before they reach them?

## Alternatives evaluated

### 1. Azure API Management

A managed API gateway; routing, JWT validation, rate limiting and CORS are set as policies on each API and operation.

| Pros | Cons |
|---|---|
| JWT validation is a built-in policy (`validate-jwt`) that reads the public key from Auth Service's key endpoint; no code of our own | No local emulator: in `docker compose` the client calls the services directly, so routing and rate limiting at the edge are tested only in the dev cloud environment |
| Rate limiting per client or per IP is a built-in policy, which protects login | Policies are written in APIM's own format, which adds to the vendor lock-in accepted in ADR-002 |
| Routing, CORS and request size limits live in one place instead of in every service | Tiers differ a lot in price, networking and SLA; the tier must be chosen with care |
| Managed service with an SLA; no gateway instances of our own to run, patch or scale | One more hop on every request |
| Managed Identity and Key Vault references for any secret the Gateway needs (ADR-002) | |

### 2. Our own gateway on YARP, hosted on Container Apps

A small .NET service built on YARP (Microsoft's reverse proxy library), deployed as one more container app.

| Pros | Cons |
|---|---|
| Same .NET stack (ADR-002) and same hosting as the services (ADR-004) | It is our code: we write, test, patch and keep it available, including keeping at least two replicas running |
| Runs in `docker compose` exactly as in the cloud | Rate limiting, CORS, request limits and logging are configured or written by us |
| JWT validation with the standard ASP.NET Core JwtBearer handler, the same code the services use | No web application firewall or API analytics out of the box |
| No vendor-specific policy format; routes live in `appsettings` | |

### 3. Azure Application Gateway with WAF

A regional layer-7 load balancer with path-based routing and a web application firewall.

| Pros | Cons |
|---|---|
| Path-based routing to each service and TLS termination | Does not validate JWTs, so it cannot reject unauthenticated requests at the edge; every service does it alone |
| Web application firewall against common attacks | No rate limiting per client; only coarse WAF rules |
| Managed, with an SLA | Billed per hour while running, and a load balancer is a heavier tool than two routes need |

### 4. Azure Front Door with WAF

A global entry point with routing, a web application firewall and a CDN.

| Pros | Cons |
|---|---|
| Global edge, web application firewall and rate limiting by IP | Does not validate JWTs, so unauthenticated requests reach the services |
| Could also serve the SPA, taking over the role of Azure CDN | Built for global, multi-region traffic; DocBridge needs a single entry point for one API |
| Managed, with an SLA | Rate limiting is only by IP and WAF rule, not per user |

## Decision

**Option 1: Azure API Management.**

API Management is the only option that does all three Gateway jobs without code of our own: it routes each request to Auth Service or DocBridge API, rejects requests without a valid JWT, and limits the request rate. Application Gateway and Front Door (options 3 and 4) route traffic but cannot check a JWT, so they would let unauthenticated requests through to the services. A YARP gateway (option 2) can do everything, but then the Gateway is code we write and a service we keep available. That is the same trade-off ADR-004 decided against: we pick managed infrastructure over infrastructure we run ourselves.

Specifics of the decision:

- The `validate-jwt` policy applies to every operation except login, token refresh and the public signing keys. The Gateway reads the public key from the key endpoint of Auth Service; it never holds the signing key (ADR-001).
- Login gets a strict rate limit per IP address; all other operations get a rate limit per user.
- The services keep validating the JWT themselves (ADR-001). The Gateway is the first line, not the only one, so a request that reaches a service some other way is still rejected.
- The services accept traffic only from the Gateway. How that is enforced (internal Container Apps ingress with network integration, or IP restrictions) depends on the API Management tier.
- The tier must have an SLA of at least 99.9%, which rules out the Developer tier.

We knowingly accept that the Gateway cannot run locally: in `docker compose` the client calls the services directly. Authentication still behaves the same, because the services validate the JWT themselves; only routing and rate limiting differ and are tested in the dev cloud environment. We also accept that the policies tie this layer further to Azure (ADR-002).

## Ratified by

