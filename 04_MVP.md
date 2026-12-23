# Minimum Viable Product (MVP) Plan - Customer 360

**Status: Proposed - not built or launched.**

## Objective
Provide one or two pilot teams with a useful, governed customer-level view, initially focused on approved customer and order data.

## User journey
Discover certified dataset → review definitions and usage rules → obtain role access → query models → check freshness/quality → report issues.

## Prioritised scope
**Must:** governed customer key and limitations; approved customer attributes; order activity; agreed metrics; quality/reconciliation tests; privacy/access review; freshness monitoring and docs.  
**Should:** approved support aggregates, starter queries, automated quality notifications.  
**Could:** more segments, sources and self-service onboarding.  
**Won't:** real-time APIs, campaign activation, predictive scores, full MDM, unrestricted support text.

## Proposed architecture
Controlled RAW ingestion; dbt staging; documented identity logic; curated customer/order marts; orchestration and monitoring; governed BI access. Subject to architecture review.

## Acceptance and UAT
Business approves definitions; source/privacy owners approve scope; critical tests meet agreed thresholds; refresh and support owners named; access tested; pilot users validate:
- Find customer using approved key.
- Review order measures for an agreed period.
- Reconcile sample records to source evidence.
- Verify restricted fields are hidden.
- Check freshness and quality.
- Report an issue through the support route.

## Release and Definition of Done
Limited pilot; monitor refresh, quality and usage; triage incidents; collect feedback; expand only after acceptance. Done means criteria pass, contract/docs published, tests active, access verified, operational handover accepted and limitations visible.

## Success measures
Baseline pilot adoption, repeat usage, refresh reliability, critical-field quality, consumer satisfaction and duplicated effort before setting targets.
