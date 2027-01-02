# ADR-020: Infrastructure as code and CI/CD

**Status:** Proposed · **Date:** 02.01.2027 · **Related:** Blueprint §3, ADR-002, ADR-004, ADR-005, ADR-006, ADR-016, ADR-018, ADR-022

## Context

Deployment must be fully automated, with no secrets in the code. The repository is on GitHub, everything runs on Azure, and the databases cannot be reached from GitHub. How do we describe the infrastructure and deploy it?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Bicep with GitHub Actions** | Supports every Azure feature at once; no state file | Azure only; less exact previews |
| 2. Terraform with GitHub Actions | Works with many clouds; precise plan | A state file with sensitive values to store and protect |
| 3. Pulumi in C# | Our own language | State to store; smaller community |

## Decision

**Option 1.** We are on Azure anyway (ADR-002), so the portability of Terraform gives us little, and Bicep has no state to protect. We accept less exact previews.

- **Environments.** Dev and prod, same templates, different parameters. Prod waits for a manual approval. GitHub offers this for private repositories only on the Enterprise plan; otherwise prod is started by hand.
- **Sign-in.** GitHub signs in to Azure through OpenID Connect, so it stores no Azure secret. The deployment token of Static Web Apps is read from Azure at run time.
- **Order.** Build and test → images → Bicep → migrations → new versions of services, workers and SPA.
- **Migrations** run inside our network as Container Apps jobs, one per service. A failure stops the deployment. They must work with both the old and the new code.
- **Initial data.** Users, teams, binders, folders, membership and the credentials record of our components, the same in every environment. Auth Service and the DMS Service each load their own part. The list is in the repository without passwords; those are put into Key Vault once. A repeated run adds what is new and updates two flags: user disabled, DocBridge enabled for a team.
- **Secrets** stay in Key Vault and are referenced by name. Bicep never handles their values.
