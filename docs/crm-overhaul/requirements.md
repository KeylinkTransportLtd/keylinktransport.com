---
created: "2024-10-07"
updated: "2024-10-23"
record_type: "Requirements"
stage: "draft"
---

# Requirements

Numbered so each can be accepted or rejected. Owners are roles, not names.

## Customer and lead record

- R-01 A customer record holds legal name, trading name, addresses, contacts, credit terms and account status.
- R-02 A contact record holds name, role, phone, email and consent to be called.
- R-03 Every quote, load, invoice and call note attaches to the customer record.
- R-04 A lead exists before the customer does, with a source and an owner.
- R-05 Duplicate customer detection on create by name and phone.

## Quote

- R-06 A quote captures origin, destination, pickup and delivery windows, commodity, weight, pallets, dimensions and accessorials.
- R-07 Accessorials are chosen from a fixed list, each with a rate or the word included.
- R-08 A quote prints to one page with the terms on it.
- R-09 Quote holds expire automatically at a set number of days.
- R-10 Lost quotes are closed with a reason, not deleted.

## Load and dispatch

- R-11 A load is created from a quote and cannot exist without one.
- R-12 A load carries a driver, unit and trailer, each assigned and timestamped.
- R-13 Status changes are timestamped and attributable.
- R-14 Driver arrival and departure at each stop are recorded, from the driver app with a fallback for dispatch.
- R-15 Free time and detention accrue from those stamps against the quoted terms.

## Documents

- R-16 POD upload from the driver app, with a dispatch upload fallback.
- R-17 BOL, POD, scale tickets and photos attach to the load.
- R-18 Documents are retrievable by customer, load and date.
- R-19 Retention periods are configurable.

## Billing

- R-20 Invoice lines are generated from the quote and the timestamped accessorials, never typed freehand.
- R-21 An invoice can be held with a reason.
- R-22 Aged receivables report by customer.

## Compliance

- R-23 Driver licence, medical, abstract and training records with expiry alerts at 90, 30 and 7 days.
- R-24 A driver can be blocked from assignment while a document is expired.
- R-25 Random selection and pool history for drug and alcohol testing.

## Reporting

- R-26 Revenue and margin by lane, customer and driver.
- R-27 Quote-to-book ratio by source.
- R-28 On-time pickup and delivery against the booked window.

## Access

- R-29 Roles: owner, dispatcher, billing, compliance, driver, read-only.
- R-30 Every field change is logged with user and time.
- R-31 Drivers see only their own loads and their own documents.

## Non-functional

- R-32 Works on a phone in sunlight at a dock.
- R-33 Loads in under two seconds on the yard wifi and under four on LTE.
- R-34 Offline queue for stamps and photos, syncing when signal returns.
- R-35 Canadian data residency.
- R-36 Export of all data in an open format on request.

## Changes

- 2024-10-23 Corrected the unit mix.
