# Utang Tracker

A small web app for a sari-sari store owner to track customer credit (utang).

## Community Problem
In my barangay, sari-sari store owners struggle to keep track of customers' credit because the notebook is easy to lose and hard to total. A web page where the owner can record and settle credit per customer would help.

**Community:** Sari-sari store, Brgy. [Ipil, Zamboanga Sibugay]
**Who hasangayproblemobleThe*storesownerowner
**How do they handle it todaWritesrcreditredit in a notebook; pages get lost and totals are wrongFR-01FR-01
FR-01: The owner can add a credit entry: customer name, item, amount, date.

## Acceptance Criteria
1. Saving with a blank customer name shows an error and saves nothing
2. An amount of 0 or less is rejected
3. Entries are still there after a page refresh
4. A future date is rejected
5. Owner can mark an entry as Settled / Unpaid and delete it

## Features
- Add credit entry (FR-01)
- 2nd feature: Search + filter by All / Unpaid / Settled, with totals for Total Unpaid / Total Settled
- Mark as Settled / Unpaid, Delete entry

## How to use
1. Open the app
2. Fill in Customer Name, Item, Amount, Date
3. Click Add Entry
4. Use Search or Filter to find entries
5. Click Settled when paid

## Note
Made-up demo data only (RA 10173). No real personal data.

## Tech
One HTML page + saved records. No login, no server, no database needed for the concept.
> Tested on phone - Nov 28, 2026
