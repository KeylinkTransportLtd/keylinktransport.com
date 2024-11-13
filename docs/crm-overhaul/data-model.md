---
created: "2024-10-22"
updated: "2024-11-12"
record_type: "Data model"
---

# Data model

Entities, keys and the fields we must hold. Personal data is marked P and health data H, because the privacy work and the consent wording depend on this list.

## Customer

id, legal_name, trading_name, status, credit_terms, tax_number
Address (1..n): line1, line2, city, province, postal, P contact_name, P phone
Contact (1..n): P name, P role, P phone, P email, consent (bool), consent_at

## Lead

id, P company, P contact, source, owner, status, lost_reason
Links to customer when converted, never deleted.

## Quote

id, customer_id, status, issued_at, expires_at, P shipper_contact
Stop (2..n): sequence, address_id, window_start, window_end, notes
Line (0..n): description, quantity, rate, included (bool)

## Load

id, quote_id, status, driver_id, unit_id, trailer_id, broker_ref
Stop (2..n): sequence, address_id, arrived_at, departed_at, free_minutes
Accessorial (0..n): type_id, rate, quoted (bool), applied_at
Stamp (0..n): type, at, by, source (app or dispatch)

## Document

id, load_id, kind (BOL, POD, scale, other), file_ref, uploaded_by, uploaded_at
Retention class.

## Invoice

id, customer_id, status, held, hold_reason, issued_at, due_at, total
Line (1..n): source (quote or accessorial), description, quantity, rate
Payment (0..n): received_at, amount, method, reference

## Driver

id, P legal_name, P phone, P address, licence_number, licence_class,
H medical_expiry, H drug_pool, hire_date, status, unit_default

## Driver document

id, driver_id, kind, P file_ref, issued_at, expires_at, verified_by, verified_at

## Unit and trailer

id, plate, year, make, vin, ownership (owned, leased, partner), inspection_due, active

## Accessorial type

id, label, default_rate, taxable, active

## Events

id, entity, entity_id, action, actor, at, before, after
Written by trigger, never by hand.

## Notes on the shape

- Every stop is its own row so a multi-stop load is not a text blob.
- Free time lives on the stop, so detention is arithmetic against the quoted terms.
- The writer never types a rate on an invoice. Lines come from the quote.
- P and H drive both retention and the consent text.
- No soft-deleted loads. Status is the history.

## Changes

- 2024-11-12 Cut the pallet count after the second read.
