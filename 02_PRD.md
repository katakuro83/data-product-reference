# Product Requirements Document (PRD) - Customer 360

**Status:** Illustrative

## Vision and boundaries
Enable authorised teams to make better customer decisions using reliable, understandable and responsibly managed data. This is an analytical data product, not an operational customer master, campaign tool or automated decision engine.

## Personas
| Persona | Job to be done |
|---|---|
| Customer Analyst | Analyse activity across orders and support |
| CRM Manager | Build approved, consistent segments |
| Support Analyst | Understand service demand in customer context |
| BI Analyst | Reuse certified definitions |

## Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Governed analytical customer key and documented resolution rules | Must |
| FR-02 | Approved customer profile attributes | Must |
| FR-03 | Order activity at documented grain | Must |
| FR-04 | Approved support metadata only | Must |
| FR-05 | Role-based access | Must |
| FR-06 | Freshness and quality status | Must |
| FR-07 | Definitions, lineage and usage documentation | Must |
| FR-08 | Approved segmentation attributes | Should |

## Non-functional requirements
Least-privilege security; privacy and minimisation; observable pipelines; agreed freshness (daily is an assumption only); maintainable transformations; understandable documentation; scalable models.

## Logical model
| Model | Grain |
|---|---|
| `dim_customer` | One row per resolved analytical customer |
| `fct_customer_orders` | One row per order line item |
| `fct_support_interactions` | One row per approved interaction |
| `customer_360_snapshot` | One row per customer per snapshot date |

Identity resolution, guest-order handling and historical changes require business agreement.

## Metric definitions to approve
Customer; active customer; distinct eligible orders; net sales (discount, tax, returns, refunds and currency rules); eligible support interactions. Do not publish until owners approve definitions.

## Quality and acceptance
Test key completeness, duplicate resolution, referential integrity, source reconciliation, freshness and role visibility. Release readiness requires approved metric owners, passing agreed tests, verified controls, visible refresh status and consumer documentation.
