# Proof of Concept (PoC) Plan — Customer 360

**Status: Proposed — not executed.** Illustrative timebox: 2–3 weeks.

## Purpose and hypotheses
Test whether selected customer, order and support data can form a useful analytical view while meeting identity, quality, privacy and access expectations.

- H1: A sufficiently reliable customer key/matching approach exists.
- H2: Core customer and order attributes reconcile to source totals.
- H3: Approved support metadata adds useful context.
- H4: The model supports a priority user scenario.
- H5: Privacy controls can be applied without unnecessary exposure.

## Scope
**Include:** limited masked/non-production extracts, identifier profiling, draft identity matching, small model, quality/reconciliation checks and consumer walkthrough.  
**Exclude:** production deployment, campaign activation, real-time processing, predictive models and unrestricted support text.

## Experiment
1. Confirm owners, purpose and access approvals.
2. Profile identifiers, nulls, duplicates and update patterns.
3. Compare identity rules.
4. Build a model with explicit grain.
5. Reconcile selected order metrics.
6. Validate a priority consumer scenario.
7. Review privacy, security and operational risks.

## Example SQL
```sql
SELECT COUNT(*) AS total_rows,
       SUM(CASE WHEN customer_id IS NULL THEN 1 ELSE 0 END) AS missing_ids
FROM raw_orders;

SELECT customer_id, COUNT(*) AS n
FROM stg_customers
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

## Success evidence
Identity coverage and ambiguity accepted; source totals within pre-agreed tolerance; critical fields meet pre-agreed thresholds; user scenario demonstrated; privacy review passed; technical/operational risks documented.

## Deliverables and decision
Profiling summary, identity options, draft model, test results, privacy notes and recommendation: proceed, revise or stop. Thresholds must be set before testing.

**Conclusion template:** hypotheses; evidence; limitations; risks; decision; approvals; next step. This repository contains a plan, not evidence of execution.
