# Business Requirements Document (BRD) - Customer 360

**Status:** Illustrative | **Owner:** Proposed Data Product Manager

## Business context and problem
The fictional retailer holds customer profiles, orders and support interactions in separate systems. Teams use fragmented extracts and inconsistent customer definitions, creating repeated reconciliation and incomplete customer analysis.

## Objectives
1. Establish a consistent customer-level analytical view.
2. Reduce duplicated data preparation.
3. Standardise customer and order metrics.
4. Enable approved cross-domain analysis.
5. Improve ownership, quality and permitted-use transparency.

## Expected benefits
| Area | Expected benefit | Evidence |
|---|---|---|
| Efficiency | Less repeated preparation | Task-time baseline |
| Consistency | Shared definitions | Report reconciliation |
| Customer insight | More complete context | Consumer feedback |
| Governance | Clearer access and ownership | Access/audit reviews |

No quantified benefit is claimed.

## Stakeholders
Executive Sponsor; Marketing/CRM; Customer Support; Data Product Manager; Data Engineering; Analytics Engineering; Governance/Privacy; source owners; BI analysts.

## Scope
**In:** approved customer attributes, order activity, selected support metadata after privacy review, shared metrics, quality/freshness, access and documentation.  
**Out initially:** real-time serving, campaign execution, predictive churn/LTV, unrestricted support text, replacement of operational systems or enterprise MDM.

## Business requirements
| ID | Requirement | Priority |
|---|---|---|
| BR-01 | Consistent analytical customer identifier | Must |
| BR-02 | Connect approved customer and order data | Must |
| BR-03 | Shared customer/order metric definitions | Must |
| BR-04 | Role-based access and privacy controls | Must |
| BR-05 | Visible freshness and quality status | Must |
| BR-06 | Lineage and documentation | Should |

## Success measures
Adoption by intended teams; fewer conflicting customer counts; reduced manual preparation; quality/freshness against agreed targets; no unauthorised disclosure. Baselines and targets must be agreed before launch.

## Assumptions, dependencies and risks
Stable identifiers, source-owner participation, approved use and access, agreed metric definitions and supported platform. Risks include duplicate identities, incomplete consent, inconsistent metrics, schema changes and low adoption.

## Business acceptance
Sponsor and domain owners approve use cases, scope, definitions, controls, measurement approach and named product/operational owners.
