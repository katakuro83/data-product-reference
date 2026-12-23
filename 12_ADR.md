# Architecture Decision Records - Customer 360

**Status:** Illustrative proposed decisions, not implemented architecture.

## ADR-001 - Governed analytical customer key
**Context:** Source systems may use different IDs, duplicates, guest records and merged accounts.  
**Decision:** Introduce governed `customer_key`; keep source mappings in a restricted layer.  
**Options:** Single source ID; expose multiple IDs; analytical key.  
**Rationale:** Stable consumer interface while isolating identity complexity.  
**Consequences:** Identity rules/owner required; mapping data needs tighter access; ambiguous matches monitored.

## ADR-002 - Layered data architecture
**Context:** Need lineage, reusable transformations and separation of source and consumer models.  
**Decision:** Controlled RAW, standardised staging and curated analytical layers.  
**Options:** Direct source-to-dashboard; single layer; layered warehouse.  
**Rationale:** Better traceability, testability and maintainability.  
**Consequences:** More operational components; standards and ownership required; raw data protected.

## ADR-003 - Exclude support free text from MVP
**Context:** Conversations may contain personal/sensitive information.  
**Decision:** Exclude descriptions/transcripts; consider only approved structured metadata.  
**Options:** All fields; metadata only; no support data.  
**Rationale:** Potential value with reduced exposure, subject to privacy review.  
**Consequences:** Some use cases deferred; field-level approval required.

## ADR-004 - Start with scheduled batch
**Context:** Initial consumers need analytics; real-time need unproven.  
**Decision:** Plan scheduled batch; daily cadence is an assumption to validate.  
**Options:** Streaming; micro-batch; batch.  
**Rationale:** Simpler starting point for stated use cases.  
**Consequences:** Communicate latency; define late data/reruns; revisit if evidence changes.

## ADR-005 - Publish quality and freshness signals
**Context:** Consumers need evidence of trust and currency.  
**Decision:** Monitor quality and freshness with named ownership.  
**Options:** Consumer-discovered defects; checks without owner; monitored checks/escalation.  
**Rationale:** Trust is a product capability.  
**Consequences:** Maintain thresholds/alerts and agree operational ownership.

## ADR template
ID/title; status; date/owner; context; options; decision/rationale; consequences/risks; related requirements, contracts and roadmap items.
