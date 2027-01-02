# ADR-017: Regions and data residency

**Status:** Proposed · **Date:** 28.12.2026 · **Related:** Blueprint §2, §8, ADR-001, ADR-006, ADR-007, ADR-008, ADR-011, ADR-015, ADR-018, ADR-020

## Context

Hospitals can be in different regions, and laws may limit where clinical documents are stored. The client has not stated its requirements yet. Release 1 has one organization and one deployment. How many regions does it run in, and what does it prepare?

## Options

| Option | Pros | Cons |
|---|---|---|
| **1. One region, stored with every destination** | Simplest and cheapest; no data migration later | All documents are in one region; its outage stops the system |
| 2. File processing per region, the rest central | Files never leave their region; still one list of jobs | More resources per region; one upload per region |
| 3. A full copy of the system per region | Strongest separation | No single view of a batch; highest cost |
| 4. Only staging per region | Small change | Files still leave their region during processing |

## Decision

**Option 1.** Release 1 has to prove that the pipeline works. Storing the region now costs almost nothing and saves a migration later. **Option 2 is the direction for Release 2**, with an ADR of its own.

**Condition:** before real documents are loaded, the client confirms that the documents of all teams may be stored in the chosen region.

- The DMS sets the region of a team from its deployment settings.
- DocBridge stores the region with each destination. It has no effect in Release 1.
- The region is a parameter of the deployment (ADR-020).

**For Release 2:** an upload link, a verified copy, a queue, retention and encryption keys per region; downloads from the region of the team. Still open: where the list of teams is stored, and whether names may leave their region.
