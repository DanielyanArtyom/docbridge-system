# ADR-013: Real-time status updates

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 28.12.2026 |
| Related | Blueprint PAS-001 §4 JS-4, JS-6, §5 High level design, §6 US-5, ADR-001, ADR-002, ADR-003, ADR-004, ADR-005, ADR-009, ADR-012, ADR-014, ADR-016, ADR-022 |

## Context

Task statuses update automatically, without any action from the user (JS-4, US-5).

Statuses are changed by workers on Azure Functions: Creator AF, Imp. AF, Delivery AF, Timer AF and Dead-letter AF (ADR-003, ADR-009, ADR-014), and by DocBridge API when the submitter cancels a task (ADR-012). The HTTP services run on Container Apps (ADR-004) behind the Gateway (ADR-005).

The system is designed for 200 concurrent users. A user may see only the jobs they submitted and the jobs with a destination in their teams (JS-6), so a status update must reach only users who may see that job. The DocBridge database is the source of truth for every status (ADR-009).

## Decision required

How do status changes reach the browsers of the users who may see them?

## Alternatives evaluated

### 1. Azure SignalR Service in serverless mode

A managed service holds the WebSocket connections; workers send messages to it through the Functions SignalR output binding, and DocBridge API decides who receives which updates.

| Pros | Cons |
|---|---|
| Managed connections: no WebSocket servers of our own to scale | Another Azure-specific service, adding to the lock-in accepted in ADR-002 |
| Workers publish through a built-in Functions output binding, with no HTTP calls to our API | Billed per unit and per message on top of the other services |
| First-party .NET and JavaScript clients with automatic reconnect | Local runs need the SignalR emulator in place of the service |
| Groups map directly to "users who may see this job" | The service does not know our access rules: we add connections to groups, and have to add them again after a reconnect |

### 2. SignalR hub inside DocBridge API

DocBridge API hosts a SignalR hub on Container Apps; workers call the API to push updates.

| Pros | Cons |
|---|---|
| No new Azure service; everything runs in `docker compose` | With several API replicas, connections need sticky sessions and a backplane (for example Redis) so a message reaches the replica holding the connection |
| Full control over the hub | Long-lived connections stay on the API replicas and count against their capacity |
| | Workers need an internal API route to push updates |

### 3. Azure Web PubSub

A managed WebSocket service with a plain WebSocket protocol; workers publish through its SDK or output binding.

| Pros | Cons |
|---|---|
| Managed connections and groups, like option 1 | Plain WebSockets: reconnect and message handling are ours to write on the client |
| Standard WebSocket protocol, not tied to SignalR clients | Same lock-in and extra cost as option 1, with less fit to the .NET stack |

### 4. Polling

The client asks DocBridge API for the job's state every few seconds.

| Pros | Cons |
|---|---|
| Simplest: no new service, works through the Gateway as is | Updates arrive only on the next poll |
| No connection state anywhere | 200 users polling every 3 seconds is about 70 requests per second, almost all returning nothing new, through the Gateway, the API and the database |

## Decision

**Option 1: Azure SignalR Service in serverless mode.**

Workers publish status changes through the built-in SignalR output binding, and the service holds all WebSocket connections. We run no WebSocket servers ourselves. A hub inside the API (option 2) needs sticky sessions and a backplane, Web PubSub (option 3) leaves reconnect handling to us, and polling (option 4) loads the whole request path for updates that are mostly empty.

Specifics of the decision:

- **Connection.** When the app starts, the client asks DocBridge API for a connection, through the Gateway and with its JWT. The API returns the address of SignalR Service and a short-lived token for the user. The browser then connects straight to SignalR Service, not through the Gateway.
- **No separate subscription.** SignalR Service knows only connections, so somebody has to tell it which connection gets the updates of which job. DocBridge API does this when the client reads a job or the list of jobs. The request names the connection. The API checks the access as for any read (US-5), adds the connection to the group of each job it is about to return, and only then reads the statuses, so no change slips in between. The client cannot join a group by itself.
- **Publishers.** Every component that changes a task status publishes it to the job's group after its database commit: Creator AF, Imp. AF, Delivery AF, Timer AF, Dead-letter AF, and DocBridge API when a task is cancelled (ADR-012). They sign in to SignalR Service through Managed Identity, without a key.
- **Content.** A message carries the task ID, the new status and the failure reason, never names of files, teams or people. The client loads tasks page by page, so it does not calculate the aggregate job status itself: it re-reads the counts and the status from DocBridge API, at most once every 2 seconds (ADR-009).
- **Best effort.** The database is the source of truth, and a lost message does no harm. SignalR Service does not keep the groups of a connection after a reconnect. After a reconnect the client reads the job again, which returns the current statuses and turns the updates on again.
- **Losing access.** DocBridge does not learn that a user was removed from a team, because the DMS does not call it (ADR-001). Their open connection keeps receiving the updates of the jobs it already gets. Every new read of a job is checked again.
- **Tier.** Production uses the Standard tier with an SLA of 99.9%. The Free tier has no SLA and allows only 20 connections. If SignalR Service is down, deliveries go on and jobs can still be read, and the user sees the new statuses after reloading the page.

We knowingly accept another Azure-specific service and its cost, an emulator for local runs, and that a user removed from a team can receive bare statuses of an open job until the connection ends.

## Rollout note

The documentation of the local emulator confirms serverless mode but does not mention groups, so check them first when the local setup is built.

## Ratified by

