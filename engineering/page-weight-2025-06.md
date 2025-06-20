---
created: "2025-06-10"
updated: "2025-06-19"
record_type: "Technical log"
host: "GoDaddy page builder"
---

# Page weight, June 2025

Measured because two shippers said the site "takes a while" and one abandoned a quote form on a phone.

## Method

Chrome, throttled to Fast 3G, cache cleared between runs, three runs per page and the middle one kept. Measured at the office and on LTE from the yard.

## Result, homepage

| Run | Requests | Transferred | Load |
| --- | --- | --- | --- |
| Fast 3G, office | 74 | 4.1 MB | 9.8 s |
| Fast 3G, yard | 74 | 4.2 MB | 10.4 s |
| LTE, yard | 74 | 4.2 MB | 3.9 s |

The lander response is 61 kB. The 4 MB is the page builder the GoDaddy plan wraps around it. The single largest item is the hero image at 1.7 MB, served at full resolution to a 390 px viewport.

## The template

Squarespace's own scripts are 41 of the 74 requests and 1.9 MB. The page cannot be made much lighter inside the template without losing sections we use.

## What can be fixed now

- Hero replaced with a 240 kB version, set to the right size at each breakpoint
- Two unused gallery blocks removed
- Font sizes restrained to two weights

## What cannot

The editor scripts load on every page whether or not the page is edited. Deferred, they still arrive.

## LCP

6.4 s on Fast 3G before the fix, 3.1 s after. Target is 2.5 s.

## Conclusion

The template costs us about 2 MB before any content. On a yard phone that is a lost form. Worth raising in the next platform review.

## Changes

- 2025-06-26 Added the section on the dock notes.
- 2025-07-08 Second read. Tightened the access window and removed the repetition.

## Changes

- 2025-06-19 Corrected the unit mix.
