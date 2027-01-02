# ADR-013: Real-time status updates

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §4 JS-4, §6 US-5, ADR-001, ADR-003, ADR-009, ADR-016, ADR-022

## Context

Statuses change in the workers and must appear in the browser by themselves, only for users who may see the job. The target is 200 concurrent users. How do the changes reach the browser?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. Azure SignalR Service, serverless** | Holds the connections for us; workers publish through a ready binding; clients reconnect by themselves | One more Azure service to pay for; we manage who is in which group |
| 2. SignalR hub in DocBridge API | No new service | Several replicas need sticky sessions and Redis |
| 3. Azure Web PubSub | Managed connections | We write reconnects and message handling |
| 4. Polling | Simplest | About 70 mostly empty requests per second |

## Decision

**Option 1.** We run no WebSocket servers, and the workers publish without calling our API. We accept one more Azure service.

- **Connection.** DocBridge API gives the client the address and a short-lived token. The browser then connects directly to SignalR Service.
- **Who gets what.** When the client reads a job or the list, the API checks the access, adds the connection to the group of each job, and only then reads the statuses. There is no separate subscription, and a client cannot join a group itself.
- **Publishers.** Creator AF, Imp. AF, Delivery AF, Timer AF and Dead-letter AF, each after its commit, through Managed Identity.
- **Content.** Task ID, status and failure reason, never names. The client re-reads the counts and the job status at most every 2 seconds.
- **Lost messages do no harm:** the database has the truth. After a reconnect the client reads the job again, which also turns the updates on again.
- **Lost access.** A user removed from a team keeps getting bare statuses of an open job until the connection ends. Accepted.
- **Tier.** Standard in prod (SLA 99.9%). If the service is down, deliveries go on and reloading the page shows the statuses.

**Check first:** the documentation of the local emulator does not mention groups.
