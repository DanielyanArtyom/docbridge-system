# ADR-005: API gateway

| Field | Value |
|---|---|
| Status | Proposed; where the Gateway runs is still open |
| Date | 29.12.2026 |
| Related | Blueprint PAS-001 §3 Definition of Done, §5 High level design, §6 US-1, US-2, ADR-001, ADR-002, ADR-004, ADR-016, ADR-022 |

## Context

The client (SPA) calls three HTTP services: Auth Service, DMS Service and DocBridge API (ADR-001). They run on Azure Container Apps and have no public address (ADR-004, ADR-022). Blueprint §5 puts a Gateway in front of them as the single public entry point for API requests.

Two roles are kept apart: the Gateway picks the service, Container Apps ingress picks the replica.

Every API endpoint except sign-in, session refresh and the public signing keys must reject unauthenticated requests (§3 Security). Auth Service is the only service that holds the JWT signing key, and it puts the role of the user in the JWT. Admin requests are allowed only for an administrator (US-2). Sign-in is the only endpoint where a user without a token sends a password, which makes it the target for password guessing.

File bytes do not pass through the Gateway: the browser uploads to and downloads from staging directly (ADR-008, ADR-015), and Delivery AF calls the DMS Service inside our network. The Gateway carries only small JSON requests. The design targets are 200 concurrent users and 99.9% availability.

The status channel (ADR-013) and the static files of the SPA (ADR-019) are separate decisions.

## Decision required

Which component is the Gateway: the single public entry point that routes requests to the three services and rejects unauthenticated requests before they reach them?

## Alternatives evaluated

### 1. Azure API Management

A managed API gateway; routing, JWT validation, rate limiting and CORS are set as policies on each API and operation.

| Pros | Cons |
|---|---|
| JWT validation is a built-in policy (`validate-jwt`) that works with tokens of our own Auth Service and can read the role | Only the more expensive tiers reach services without a public address: Standard v2, about $700 per month, is the cheapest one for production |
| Rate limiting per IP address or per user is a built-in policy, which protects sign-in | No local emulator: in `docker compose` the client calls the services directly |
| Routing and CORS live in one place instead of in every service | Policies are written in the format of API Management, which adds to the lock-in accepted in ADR-002 |
| Managed service with an SLA of 99.95%; no gateway instances of our own to run, patch or scale | One more hop on every request |

### 2. Our own gateway on YARP, hosted on Container Apps

A small .NET service built on YARP (Microsoft's reverse proxy library), deployed as one more container app.

| Pros | Cons |
|---|---|
| Same .NET stack (ADR-002) and same platform as the services (ADR-004), at the price of one more container app | It is our code: we write, test, patch and keep it available |
| No servers to run: the platform restarts and scales the gateway | Needs a second Container Apps environment with a public address, because the environment of the services is internal (ADR-022) |
| Runs in `docker compose` exactly as in the cloud, including the role check | Rate limiting, CORS and logging are configured or written by us |
| JWT validation with the same standard ASP.NET Core handler the services use | The only public entry point of the system becomes our responsibility |

### 3. Our own gateway on a virtual machine

The same kind of gateway (YARP, or a ready-made proxy such as nginx or Envoy) on a virtual machine inside our network, with a public IP address.

| Pros | Cons |
|---|---|
| Stands in our virtual network, so it reaches the private services directly, with no expensive tier | We operate the machine: system updates, TLS certificates, restarts, monitoring |
| Full control over every part, and a small machine is cheap | One machine is a single point of failure: while it is down or restarting, the whole API is down. A second machine needs a load balancer in front |
| Packed as a container, it runs in `docker compose` too, including the role check | Rate limiting, CORS and logging are configured or written by us |
| | ADR-004 rejected virtual machines for the services for the same reasons |

### 4. Azure Application Gateway with WAF

A regional layer-7 load balancer with path-based routing and a web application firewall.

| Pros | Cons |
|---|---|
| Path-based routing and TLS termination | JWT validation is in preview, has no SLA and accepts only Microsoft Entra ID tokens, not the tokens of our Auth Service |
| Web application firewall against common attacks, with rate limiting per IP address | No rate limiting per user |
| Managed, with an SLA | |

### 5. Azure Front Door with WAF

A global entry point with routing, a web application firewall and a CDN.

| Pros | Cons |
|---|---|
| Global edge, web application firewall and rate limiting per IP address | Same limit as option 4: JWT validation is in preview and accepts only Microsoft Entra ID tokens |
| Managed, with an SLA | Built for global, multi-region traffic; Release 1 has one region |

## Decision

**Our own gateway, built on YARP and packed as a container.**

Options 4 and 5 are ruled out: they cannot check the tokens of our Auth Service. API Management (option 1) does everything we need, but the cheapest production tier that reaches our private services costs about $700 per month, and it cannot run locally. A gateway of our own costs far less, uses the same .NET stack as the services, and runs in `docker compose` exactly as in the cloud, including the administrator role check. In return, the only public entry point becomes our responsibility.

**Where it runs is still open:** Container Apps (option 2) or a virtual machine (option 3). The container is the same in both cases, so the choice changes only the deployment. It has to be made before the first deployment to the cloud. With a single virtual machine, every restart stops the API, against the design target of 99.9%.

These rules hold wherever it runs:

- **Signing keys.** Auth Service publishes its public keys together with a small OpenID configuration document that holds its `issuer` and the address of the keys. It does not become a full OpenID provider. The Gateway and the services cache the keys, so Auth Service publishes a new key before it starts signing with it, and keeps the old one until the last token signed with it expires.
- **Authentication.** The Gateway checks the JWT on every operation except sign-in, session refresh and the public signing keys. A request without a valid JWT gets 401.
- **Administrator role.** For admin operations of Auth Service and the DMS Service, the Gateway also checks the role in the JWT. A user without it gets 403.
- **Services verify the token too.** Auth Service, DMS Service and DocBridge API check the signature, the expiry and the audience of every token themselves. Other components call them past the Gateway, so the Gateway cannot be the only check.
- **Services do not repeat the role check.** Only the Gateway decides whether a user is an administrator. This holds because admin operations cannot be reached from the internet past the Gateway (ADR-022). Service tokens carry scopes, not a role, and admin operations do not accept them. The protection of super administrators (ADR-016) is not a role check: Auth Service applies it to its own data.
- **Rate limits.** Sign-in has a strict limit per IP address; all other operations have a limit per user.

We knowingly accept:

- that we write, patch and keep available the only public entry point of the system;
- no web application firewall in front of the Gateway in Release 1;
- that a service of ours which is compromised could call admin operations with the token of an ordinary user, because the role is checked only at the Gateway.

## Ratified by
