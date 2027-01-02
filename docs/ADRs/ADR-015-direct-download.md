# ADR-015: Download of documents from the DMS

**Status:** Proposed · **Date:** 02.01.2027 · **Related:** Blueprint §4 JS-7, §6 US-6, ADR-001, ADR-006, ADR-008, ADR-011, ADR-016, ADR-021, ADR-022

## Context

A member of a team can download a document a teammate submitted. The DMS keeps the document for good, staging only until 30 days after the job completes. Files are up to 1 GB and must not pass through our servers. Who gives out the document, and how?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. The DMS Service gives a short-lived SAS link** | The owner of documents and permissions decides alone; no time limit | The document storage needs a public endpoint; only delivered files can be downloaded |
| 2. DocBridge API gives a link to staging | The document storage stays private; undelivered files too | A second service gives access to documents, and only for 30 days |
| 3. The DMS Service streams the document | Storage stays private | Up to 1 GB through our servers; 240 seconds per request |
| 4. CDN with signed links | Fast | Copies of confidential documents at the edge |

## Decision

**Option 1.** Documents and the right to see them belong to the DMS, so the DMS gives them out. We accept the public endpoint, and that a link works for anyone who holds it during its 120 seconds.

- **Who.** Members of the team the document belongs to, the submitter included. Checked in the DMS database on every request, without a cache. The DocBridge flag of the team does not matter.
- **Every refusal is `404`**, whether the document does not exist or belongs to another team.
- **Link.** A user delegation SAS: read one blob, HTTPS only, 120 seconds. The browser saves the file under its original name.
- **Document ID.** The client gets it from the job, only for completed tasks in the user's teams.
- **Log.** Every link is logged with the user, document, team and time, never the link itself.
