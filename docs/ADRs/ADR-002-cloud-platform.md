# ADR-002: Cloud platform

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §3, §5, ADR-001

## Context

The team writes .NET. We need queues, serverless workers, blob storage with direct uploads, a secrets manager, static hosting and a real-time channel. Everything must run locally with `docker compose`. Which cloud do we use?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Azure** | First-party .NET support; Managed Identity, so no stored keys; emulators for Blob, Service Bus and SignalR | Vendor lock-in; the emulators do not check permissions and raise no upload events |
| 2. AWS | Widest ecosystem; same building blocks | .NET is not the primary path; local runs need a third-party tool |
| 3. Google Cloud | Strong container platform | Weakest fit for .NET; less established local emulation |

## Decision

**Option 1: Azure.** All three clouds can run this design, but Azure fits .NET best, so we write less glue code. We accept the lock-in in queues, functions and storage, and that permissions can be tested only in the dev cloud.
