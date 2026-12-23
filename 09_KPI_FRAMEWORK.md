# KPI Framework - Customer 360

**Proposed framework; targets require baseline and owner approval.**

| KPI | Definition | Dimension | Owner |
|---|---|---|---|
| Active consumer teams | Intended teams using product in period | Adoption | Product Manager |
| Repeat consumer rate | Repeat users / users with any use | Adoption | Product Manager |
| Certified use cases | Approved downstream use cases | Value | Product Manager |
| Successful refresh rate | Successful scheduled refreshes / total | Reliability | Data Engineering |
| Freshness attainment | Refreshes within agreed target / eligible refreshes | Reliability | Data Engineering |
| Customer key completeness | Non-null keys / rows requiring key | Quality | Analytics Engineering |
| Customer key uniqueness | Unique resolved keys / resolved records at defined grain | Quality | Analytics Engineering |
| Referential integrity | Fact rows with valid customer reference / eligible facts | Quality | Analytics Engineering |
| Metric reconciliation | Difference from approved source control total | Trust | Business + Analytics |
| Consumer satisfaction | Score from defined survey | Experience | Product Manager |
| Effort saved | Change in time for defined recurring task | Business outcome | Business owner |

## KPI specification
Record purpose, formula/exclusions, source and grain, owner/reviewer, cadence, baseline, target/tolerance and limitations.

## Target setting and cadence
Collect representative baseline before agreeing targets. Reliability/freshness: each run and weekly trend; quality: each run; adoption/feedback: monthly; business outcomes: quarterly. Adoption does not compensate for poor quality; pipeline success alone does not prove value.
