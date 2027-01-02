# ADR-020: Infrastructure as code and CI/CD

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 02.01.2027 |
| Related | Blueprint PAS-001 §3 Operability, Security, ADR-002, ADR-003, ADR-004, ADR-005, ADR-006, ADR-007, ADR-017, ADR-018, ADR-019, ADR-022 |

## Context

Deployment to the cloud must be fully automated, with no manual steps beyond the initial credentials setup. All configuration comes from environment variables or a secrets manager, and no secrets are stored in source code (§3).

The system is all Azure (ADR-002):

- one region in Release 1, with more possible later (ADR-017);
- three HTTP services on Container Apps (ADR-004) and two Function apps for the workers (ADR-003, ADR-007);
- one PostgreSQL server with three databases and a customer-managed key that must be set when the server is created (ADR-006, ADR-018);
- a virtual network that hides the services and the databases from the internet (ADR-022);
- Static Web Apps (ADR-019) and the Gateway (ADR-005).

Database schema changes must ship with the code that needs them. The machines that GitHub provides for a pipeline are outside our network, so they cannot reach the databases. The repository is on GitHub. The team writes .NET.

## Decision required

How do we describe the infrastructure, and how do code and infrastructure get from the repository into Azure?

## Alternatives evaluated

### 1. Bicep with GitHub Actions

Infrastructure is written in Bicep, Azure's own language for its resources; GitHub Actions builds, tests and deploys, signing in to Azure through OpenID Connect.

| Pros | Cons |
|---|---|
| First-party: new Azure resources and settings are supported from day one | Azure only: moving to another cloud means rewriting the infrastructure code |
| No state file: Azure itself is the state, so there is nothing extra to store, lock or protect | `what-if` previews are less complete than Terraform's plan |
| Modules can be deployed again for another region or environment with other parameters | |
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

- **Bicep modules.** One module per part of the system: network, storage and keys, databases, queues, HTTP services, workers, SPA. The region is a parameter (ADR-017).
- **Environments.** Two environments, dev and prod, with the same templates and different parameters. A prod deployment waits for a manual approval in GitHub, and this is the only manual step in a release. On the Free, Pro and Team plans GitHub offers such approvals only for public repositories. If the repository is private on one of these plans, a prod deployment is started by hand instead.
- **Sign-in without secrets.** GitHub Actions signs in to Azure through workload identity federation (OpenID Connect). Creating this federated identity once is the "initial credentials setup" the Blueprint allows. No Azure secret is stored in GitHub. Static Web Apps needs a deployment token of its own, so the pipeline reads it from Azure at run time after signing in.
- **Pipeline order.**
  1. Build and test.
  2. Push container images to Azure Container Registry.
  3. Infrastructure: Bicep `what-if`, then deploy.
  4. Database migrations.
  5. New Container Apps revisions, Function apps, Static Web Apps.
- **Migrations run inside our network.** Each service has its own EF Core migration bundle, packed as a container. The pipeline starts it as a Container Apps job in the environment of the services, waits for the result and stops if it failed. The databases stay closed to the internet, and GitHub needs no access to them.
- **Initial data.** Users, teams, binders, folders, team membership and the credentials record of our own components (ADR-016) are created by a script that runs as the same kind of job. Auth Service and the DMS Service each have their own part and write only to their own database. The data is the same in every environment, including production. The list is in the repository without passwords; the passwords are secrets in Key Vault, put there once during the initial credentials setup. The script can run again: it adds what is new, creates nothing twice, and updates two flags, which may differ between environments: whether a user is disabled, and whether a team has DocBridge enabled.
- **Gateway.** It is described in Bicep and deployed by the same pipeline, wherever it runs (ADR-005).
- **Backward-compatible migrations.** Migrations run before the new code. They must work with both the old and the new code version, so the old revision keeps running during a rolling update (ADR-004).
- **Configuration.** Infrastructure outputs (endpoints, resource names) become app settings. Secrets stay in Key Vault and are referenced by name; Bicep never handles secret values.

We knowingly accept that the infrastructure code is Azure-only, that previews before deployment are less exact than with Terraform, and that a failed migration has to be read in the logs of the job in Azure, not in GitHub.

## Ratified by

