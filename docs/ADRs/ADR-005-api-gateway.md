# ADR-005: API gateway

**Status:** Proposed; where the Gateway runs is still open · **Date:** 02.01.2027 · **Related:** Blueprint §3, §5, §6 US-1, ADR-001, ADR-004, ADR-016, ADR-022

## Context

The SPA calls three services that have no public address. One public entry point must route requests, reject those without a valid JWT and limit password guessing. Files do not pass through it. What is this Gateway?

## Options

| Option | Pros | Cons |
|---|---|---|
| 1. Azure API Management | JWT check and rate limits built in; managed | About $700 per month for a tier that reaches private services; does not run locally |
| **2. Our own gateway (YARP) on Container Apps** | Same .NET stack; cheap; runs locally as in the cloud; the platform restarts and scales it | Our code to write and patch; needs a second, public environment |
| **3. Our own gateway (YARP) on a virtual machine** | Stands inside our network; cheap | We operate the machine; every restart stops the whole API |
| 4. Azure Application Gateway | Managed, with a web application firewall | Cannot check the tokens of our Auth Service |
| 5. Azure Front Door | Global, with a web application firewall | Cannot check our tokens; built for many regions |

## Decision

**Our own gateway on YARP, packed as a container.** It is cheap, uses our stack and runs locally. Options 4 and 5 cannot check our tokens, and option 1 is too expensive. We accept that we maintain the only public entry point ourselves, without a web application firewall in Release 1.

**Still open:** Container Apps (2) or a virtual machine (3). The container is the same. Decide before the first deployment to the cloud.

- **JWT.** The Gateway checks it on every request except sign-in, session refresh and the public signing keys; without a valid one it answers `401`.
- **Services check it too:** signature, expiry and audience. Our components call them past the Gateway.
- **Signing keys.** Auth Service publishes its public keys and a small OpenID configuration. A new key is published before it is used; the old one stays until its last token expires.
- **Rate limits.** Sign-in per IP address, everything else per user.
- **Release 3: administrator role.** Only the Gateway checks it and answers `403` without it. Admin operations do not accept service tokens. The risk: a compromised service of ours could call them with the token of an ordinary user.
