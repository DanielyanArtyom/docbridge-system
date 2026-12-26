# ADR-013: Real-time status updates

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 07.12.2026 |
| Related | Blueprint PAS-001 §4 JS-4, JS-6, §5 High level design, §6 US-3, ADR-002, ADR-003, ADR-004, ADR-005, ADR-009 |

## Context

Task statuses update automatically, without reloading the page (JS-4, US-3). Blueprint §5 shows a Web Socket API that pushes job and task status changes to the client.

Statuses are changed by workers on Azure Functions: Creator AF, Imp. AF, Delivery AF, Timer AF and Dead-letter AF (ADR-003, ADR-009, ADR-014), and by DocBridge API when a file is deleted (ADR-012). The HTTP services run on Container Apps (ADR-004) behind API Management (ADR-005).

The system serves 200 concurrent users. A user may see only their own jobs and the jobs with a destination in their teams, including teammates' jobs (JS-6), so a status update must reach only users who may see that job. The DocBridge database is the source of truth for every status (ADR-009).

## Decision required

How do status changes made by the workers reach the browsers of the users who may see them?

## Alternatives evaluated

### 1. Azure SignalR Service in serverless mode

A managed service holds the WebSocket connections; workers send messages to it through the Functions SignalR output binding, and DocBridge API authorizes connections and group membership.

| Pros | Cons |
|---|---|
| Managed connections: no WebSocket servers of our own to scale | Another Azure-specific service, adding to the lock-in accepted in ADR-002 |
| Workers publish through a built-in Functions output binding, with no HTTP calls to our API | Billed per unit and per message on top of the other services |
| First-party .NET and JavaScript clients with automatic reconnect | Local runs need the SignalR emulator in place of the service |
| Groups map directly to "users who may see this job" | |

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
| Simplest: no new service, works through API Management as is | Updates arrive only on the next poll |
| No connection state anywhere | 200 users polling every 3 seconds is about 70 requests per second, almost all returning nothing new, through the Gateway, the API and the database |

## Decision

**Option 1: Azure SignalR Service in serverless mode.**

Workers on Azure Functions publish status changes through the built-in SignalR output binding, and the service holds all WebSocket connections. We run no WebSocket servers ourselves. A hub inside the API (option 2) needs sticky sessions and a backplane, Web PubSub (option 3) leaves reconnect handling to us, and polling (option 4) loads the whole request path for updates that are mostly empty.

Specifics of the decision:

- **Connection.** The client calls a negotiate route on DocBridge API through the Gateway, with its JWT. The API returns the SignalR Service URL and an access token bound to the user ID. The WebSocket then connects straight to SignalR Service, not through API Management.
- **Groups per job.** The client asks DocBridge API to subscribe to the jobs it shows. The API checks the same access rule as for reading the job (JS-6) and adds the connection to the group of each allowed job. A user without access is never added, so updates never leak to them.
- **Publishers.** Every component that changes a task status publishes it to the job's group after its database commit: Creator AF, Imp. AF, Delivery AF, Timer AF, Dead-letter AF (ADR-014), and DocBridge API when a file is deleted (ADR-012). All of them change statuses (ADR-009), not only Delivery AF as earlier versions of Blueprint §5 showed.
- **Content.** A message carries the task ID, the new status and the failure reason, never file contents. The client loads tasks page by page, so it does not calculate the aggregate job status itself: it re-reads the counts and the status from DocBridge API, at most once every 2 seconds (ADR-009).
- **Best effort.** The database is the source of truth. A message lost during a disconnect does not matter: after every connect or reconnect, the client reloads the job's state from DocBridge API.

We knowingly accept another Azure-specific service and its cost, and an emulator for local runs.

## Ratified by

