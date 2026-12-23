# Customer 360 Data Product — Reference Case Study

Illustrative Data Product Management portfolio case study for a fictional e-commerce retailer. Example stack: Snowflake, dbt, Apache Airflow, SQL and BI/CRM.

> **Transparency:** This is a fictional reference case study. The PoC and MVP are proposed, not executed. No production implementation or measured business benefits are claimed.

## Product
A governed analytical view combining approved customer profile, order and selected customer-support metadata for authorised analytics, CRM and support teams.

## Artefacts
- [BRD](docs/01_BRD.md) — business problem, objectives, scope and benefits.
- [PRD](docs/02_PRD.md) — users, requirements, data model and acceptance.
- [PoC Plan](docs/03_POC.md) — hypotheses, experiments and decision criteria.
- [MVP Plan](docs/04_MVP.md) — first-release scope, UAT and operating model.
- [Stakeholder Map](docs/05_STAKEHOLDER_MAP.md) — influence, interests and engagement.
- [Product Roadmap](docs/06_PRODUCT_ROADMAP.md) — phased evolution.
- [RACI Matrix](docs/07_RACI_MATRIX.md) — responsibilities and accountability.
- [Data Product Canvas](docs/08_DATA_PRODUCT_CANVAS.md) — value, users, inputs and outputs.
- [KPI Framework](docs/09_KPI_FRAMEWORK.md) — adoption, quality, reliability and value.
- [User Stories & Backlog](docs/10_USER_STORIES_BACKLOG.md) — prioritised user needs.
- [Data Contract](docs/11_DATA_CONTRACT.md) — proposed producer-consumer agreement.
- [ADR](docs/12_ADR.md) — architecture decision records.

## Conceptual architecture
```text
Customer / E-commerce / Support / Consent sources
                     |
                RAW ingestion
                     |
                dbt staging
                     |
        Customer 360 curated models
       dim_customer / fct_customer_orders
       fct_support_interactions / snapshot
                     |
          Governed access and BI / CRM
```
Conceptual only; not a deployed solution.

## Portfolio walkthrough
Explain how discovery leads to requirements, validation, MVP planning, governance and measurement. Clearly distinguish proposals from implemented experience.

## Open questions
Authoritative customer identity; guest checkout and duplicate handling; approved support fields; consent and retention; access by consumer role; required freshness.
