# ADR-020: Infrastructure as code and CI/CD

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 08.12.2026 |
| Related | Blueprint PAS-001 §3 Operability, Security, ADR-002, ADR-003, ADR-004, ADR-006, ADR-017, ADR-018, ADR-019 |

## Context

Deployment to the cloud must be fully automated, with no manual steps beyond the initial credentials setup. All configuration comes from environment variables or a secrets manager, and no secrets are stored in source code (§3).

The system is all Azure (ADR-002):

- a central control plane;
- a data plane per DMS region (ADR-017);
- Container Apps (ADR-004) and Function apps (ADR-003);
- PostgreSQL with customer-managed keys that must be set when the server is created (ADR-006, ADR-018);
- Static Web Apps (ADR-019).

Database schema changes must ship with the code that needs them. The repository is on GitHub. The team writes .NET.

## Decision required

How do we describe the infrastructure, and how do code and infrastructure get from the repository into Azure?

## Alternatives evaluated

### 1. Bicep with GitHub Actions

Infrastructure is written in Bicep, Azure's own language for its resources; GitHub Actions builds, tests and deploys, signing in to Azure through OpenID Connect.

| Pros | Cons |
|---|---|
| First-party: new Azure resources and settings are supported from day one | Azure only: moving to another cloud means rewriting the infrastructure code |
| No state file: Azure itself is the state, so there is nothing extra to store, lock or protect | `what-if` previews are less complete than Terraform's plan |
| Modules map cleanly to "control plane once, data plane per region" | |
| GitHub Actions signs in with workload identity federation, so no Azure secret is stored in GitHub | |

### 2. Terraform with GitHub Actions

Infrastructure is written in Terraform with the Azure provider; GitHub Actions runs plan and apply.

| Pros | Cons |
|---|---|
| Multi-cloud language and a large ecosystem | A state file to store, lock and protect; it holds sensitive values |
| Precise plan before apply | New Azure features can arrive in the provider later than in Bicep |
| | Its portability buys little: the resources themselves are Azure-specific (ADR-002) |

### 3. Pulumi in C#

Infrastructure is written in C#, in the team's own language.

| Pros | Cons |
|---|---|
| Same language as the services | A state backend to run (Pulumi Cloud or our own storage) |
| Full programming language for loops and conditions | Smaller community for Azure than Bicep or Terraform; mixing infrastructure with general code invites complexity |

## Decision

**Option 1: Bicep for the infrastructure, GitHub Actions for build and deployment, signed in through workload identity federation.**

We have already accepted Azure lock-in (ADR-002), so Terraform's portability (option 2) buys little, while its state file adds something to store and protect. Bicep supports every Azure feature we use from day one, including customer-managed keys at server creation (ADR-018), and needs no state. Pulumi (option 3) brings the team's language but also a state backend and a smaller Azure community.

Specifics of the decision:

- **Bicep modules.** One module for the control plane, deployed once. One module for a regional data plane, deployed once per DMS region from a list of regions (ADR-017). Shared pieces, such as key vaults and identities, have their own modules.
- **Environments.** Two environments, dev and prod, with the same templates and different parameters. Prod deployments need a manual approval in GitHub; that approval is the only manual step in a release.
- **Sign-in without secrets.** GitHub Actions signs in to Azure through workload identity federation (OpenID Connect). Creating this federated identity once is the "initial credentials setup" the Blueprint allows. No Azure secret is stored in GitHub.
- **Pipeline order.**
  1. Build and test.
  2. Push container images to Azure Container Registry.
  3. Infrastructure: Bicep `what-if`, then deploy.
  4. Database migrations as an EF Core migration bundle.
  5. New Container Apps revisions, Function apps, Static Web Apps.
- **Backward-compatible migrations.** Migrations run before the new code. They must work with both the old and the new code version, so the old revision keeps running during a rolling update (ADR-004).
- **Configuration.** Infrastructure outputs (endpoints, resource names) become app settings. Secrets stay in Key Vault and are referenced by name; Bicep never handles secret values.

We knowingly accept that the infrastructure code is Azure-only and that previews before deployment are less exact than with Terraform.

## Ratified by

