---
created: "2024-10-15"
updated: "2024-10-30"
record_type: "Workflow map"
---

# Quote to cash

    Enquiry -> Quote -> Book -> Dispatch -> Pickup -> Transit -> Delivery -> POD -> Invoice -> Cash
                       |          |                                    |
                       |          +-- assignment, 3 amendments on average
                       +-- 6% book rate, no record kept

## Enquiry

Phone or email, usually to the same dispatcher. **Today:** nothing written. **Replacement:** a lead row with source and time, created in under 10 seconds while the shipper is on the phone.

## Quote

Rate given verbally. **Today:** a number on a call, remembered. **Replacement:** the quote form from R-06, printable, with the accessorials chosen rather than recalled.

## Book

Text to the driver, line on the whiteboard. **Today:** the driver is the store of record. **Replacement:** load created from the quote, driver and unit assigned and timestamped (R-11, R-12).

## Dispatch

Verbal handover at shift change. **Today:** lost detail. **Replacement:** the board is a filtered view of the same loads, by unit and by driver.

## Pickup

Free-time clock starts at arrival. **Today:** nobody records arrival, so detention is estimated or forgotten. **Replacement:** driver stamp, fallback call by dispatch (R-14).

## Delivery and POD

Screenshot by text. **Today:** sits in a phone. **Replacement:** upload to the load before the truck leaves the dock (R-16).

## Invoice

Spreadsheet, accessorials typed from memory. **Today:** missing lines, late invoices. **Replacement:** generated from the quote plus the stamps (R-20), held if a POD is missing (R-21).

## Cash

Chase by phone. **Today:** average 47 days, some never. **Replacement:** aged report (R-22), and the POD exists so a dispute is a conversation rather than a standoff.

## Failure points to design out

1. Six quotes become one booking and the six are forgotten.
2. The whiteboard is wiped and the load is gone.
3. Detention depends on whether dispatch noticed the truck sat.
4. The POD arrives after the invoice is sent or not at all.
5. Nobody knows which lane earns and which one only looks busy.

## Changes

- 2024-10-30 Cut the pallet count after the second read.
