# Data Contract — Customer 360

**Status:** Proposed template, not an executed agreement | **Version:** 0.1

## Parties and purpose
Proposed producer: Customer Data Domain. Consumers: approved analytics teams. Define interface, semantics, quality, freshness, access and change expectations.

## Dataset interface
| Dataset | Grain | Illustrative key fields |
|---|---|---|
| `dim_customer` | One row per resolved analytical customer | `customer_key`, approved attributes, `record_updated_at` |
| `fct_customer_orders` | One row per order line item | `order_line_key`, `customer_key`, `order_id`, `order_date`, approved amounts |
| `fct_support_interactions` | One row per approved interaction | `interaction_key`, `customer_key`, date, channel, category |
| `customer_360_snapshot` | One row per customer per snapshot date | `customer_key`, `snapshot_date`, approved aggregates |

Exact schemas, types, nullability and enumerations must be agreed before build.

## Semantics
`customer_key` is a governed analytical ID, not necessarily a source ID. Identity/merge rules require approval. Ambiguous identities must not be silently merged. Guest checkout requires a decision. Support free text excluded by default.

## Quality
Agree thresholds for key completeness, uniqueness/grain, referential integrity, reconciliation, late-arriving data and defect notification. Set numeric thresholds after profiling.

## Freshness
Daily is a planning assumption, not an SLA. Agree schedule/timezone, completion window, holidays, late-data handling, notification and recovery.

## Security and privacy
Least privilege; minimum necessary fields; classification/masking; approved consent handling; retention/deletion rules; no re-identification, redistribution or use beyond approved purpose.

## Change and support
Version schema changes and notify consumers. Breaking changes need impact assessment and migration window. Define support contact/hours, severity, reporting channel and escalation.

## Approval checklist
- [ ] Producer, product owner and consumers named
- [ ] Schema, grain, identity and metrics approved
- [ ] Quality thresholds and freshness agreed
- [ ] Privacy/access approved
- [ ] Change and incident processes agreed

This is a proposal, not a signed data-sharing agreement.
