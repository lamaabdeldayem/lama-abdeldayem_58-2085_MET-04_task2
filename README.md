# Task 2: Contracts, nested data and a star schema

**Name:** Lama [Surname]
**ID:** [xx-xxxx]
**Major / Lab group:** [MAJOR-##]

CSEN1095 Data Engineering, W26

## What I did

The notebook read 283 lines and quarantined 24 of them: 4 because the student id was not two digits, a dash and four digits; 4 because `total` did not equal the sum of qty × price; 3 for a ticket type other than standard, vip or student; 3 for a qty below 1; 3 for a booking made after the event's date; 2 for a missing event; 2 for an empty tickets list; and 3 as a `duplicate booking_id`. That leaves 259 bookings with 314 ticket entries. The duplicate check runs after validation because only a booking that meets the contract should be able to claim its `booking_id`. Deduplicating first could keep an invalid first copy and throw away the valid re-send. Here every re-sent booking is an exact copy of a valid one, so swapping gives the same counts (the notebook checks this), but they would change if a first copy were broken. The field that drifted is `promo_code`. Every booking made from 20 October 2026 onwards has it, sometimes as null, and none made before that date do. My model makes it optional, so older documents still pass and get NULL in that column. `total` describes a whole booking, but `fact_ticket_sales` has one row per ticket entry, so a booking's total would repeat on every one of its rows. `SUM(total)` over the fact would give 42,000 EGP instead of the real 31,285 EGP, because each of the 55 multi-entry bookings would be counted once per entry.

## Repository contents

| Path | What it is |
|---|---|
| `task2.ipynb` | The notebook. Its first cell sets `DATA`, and every count is computed from it |
| `bookings.jsonl` | The input, unchanged |
| `quarantine.jsonl` | Rejected lines, each with its line number, `booking_id`, reason and the original record |
| `star/` | `dim_event.parquet`, `dim_student.parquet`, and `fact_ticket_sales/booked_month=YYYY-MM/` |
| `requirements.txt` | Package versions |

To run: `pip install -r requirements.txt`, then run `task2.ipynb` from top to bottom.
