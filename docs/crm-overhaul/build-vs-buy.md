---
created: "2024-10-22"
updated: "2024-11-03"
record_type: "Decision brief"
stage: "draft"
---

# Build or buy

## The options

1. Buy a Canadian trucking TMS with dispatch, POD and compliance in one product.
2. Buy a generic CRM and bolt on dispatch, which it does badly.
3. Build a narrow system on top of the data model here.

## Against buying a TMS

Most packages are priced per truck per month and the price at four trucks becomes the price at twelve. The dispatch logic suits a large fleet's rules, not a family carrier's. Two of the three vendors we looked at in 2023 wanted a full migration before a trial.

## Against a generic CRM

Cheap and quick for leads (R-01 to R-05), useless for R-11 to R-22. We would still run dispatch on a whiteboard with an expensive contact list.

## For building, narrowly

The requirement set is small and specific. The quote and dispatch core is well understood by the two people who will use it. A build keeps the data ours and the cost flat.

## The compromise recommended

Buy the front of the funnel, build the middle. Lead capture, email and call logging on a hosted CRM. Quote, load, POD, invoice and compliance built on our own model, integrating to the CRM by customer id.

## Risks

| Risk | Mitigation |
| --- | --- |
| Build stalls and we run two systems | Ship in phases, each phase stands alone |
| Nobody maintains it | One named owner, documented, boring stack |
| Data loss | Nightly export, tested restore quarterly |
| Scope creep into payroll | Out of scope in the README, held |

## Recommendation

Proceed on the compromise, phased. Phase 1 lead and customer, phase 2 quote and load, phase 3 POD and invoice, phase 4 compliance. Two people on the build, no consultants.

For decision by Sanjeev.

## Changes

- 2024-11-03 Added a line on the pallet count.
