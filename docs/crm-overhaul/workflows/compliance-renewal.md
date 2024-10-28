---
created: "2024-10-15"
updated: "2024-10-27"
record_type: "Workflow map"
---

# Driver document renewal

    Document issued -> filed -> renewal date -> alert 90/30/7 -> renewed -> filed
                                         |
                                         +-- lapses: assignment blocked

## Today

Paper folder in the office, a second folder at Sanjeev's home for medicals and drug testing, and a wall calendar in marker. The calendar is accurate until somebody moves a date and does not write it in two places.

## Replacement

One record per document (R-23). Alerts at 90, 30 and 7 days to compliance and to the driver. Assignment blocked while a licence or medical is expired (R-24), with a named override for the owner and a reason.

## Edge cases to design for

- A photograph of a new medical taken at a clinic before the paper arrives. Accepted, flagged for the original.
- A driver on leave. Alerts pause, the block stays.
- A trainee under supervision. Different rule set, same alerting.
- A lapsed document discovered at the border. The record must be readable offline.

## Audit trail

Every document view logs who and when. That matters in an audit and it protects the driver as much as the company.

## Changes

- 2024-10-27 Added a line on the unit mix.
