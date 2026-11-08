# Expense Summary

Running ledger of shared apartment costs for Viceroy Observatory Park unit 1911-528, split 50/50 between Francisco and Libby.

Full transaction history: [`expenses.csv`](./expenses.csv).

## August 2026 (move-in month — rent-free)

| Vendor | Amount |
|---|---|
| Xfinity | $41.38 |
| Xcel Energy | $132.26 |
| Domuso (rent) | $0.00 — no rent charge landed in August (free move-in month) |
| **Total** | **$173.64** |

**Each person's share (50/50): $86.82**

> Note: a separate $1,016.00 Domuso payment was made 2026-07-31 (pre-move-in/pre-August). This
> has already been paid and split between Francisco and Libby outside of this ledger, so it's
> excluded from the totals above and not tracked further here.

## September 2026

| Vendor | Amount |
|---|---|
| Domuso (rent) | $2,554.63 |
| Xfinity | $41.38 |
| Xcel Energy | $124.19 |
| **Total** | **$2,720.20** |

**Each person's share (50/50): $1,360.10**

## Latest cycle: November 2026

| Vendor | Amount |
|---|---|
| Domuso (rent) | $2,715.47 |
| Xfinity | $41.38 |
| Xcel Energy | Not found this cycle (latest statement, $137.83 dated 2026-10-15, is already counted in October) |
| **Total** | **$2,756.85** |

**Each person's share (50/50): $1,378.43** (exact half is $1,378.425)

> Note: Xcel Energy's November statement had not arrived by 2026-11-08; add it when it is emailed.

## October 2026

| Vendor | Amount |
|---|---|
| Domuso (rent) | $2,727.99 |
| Xfinity | $276.26 |
| Xfinity credits (2 × $100.00, 2026-10-13) | −$200.00 |
| Xcel Energy | $137.83 |
| **Total** | **$2,942.08** |

**Each person's share (50/50): $1,471.04**

> Notes: The Xfinity bill ($276.26, auto-pay 2026-10-26) is far above prior months ($41.38); it is
> offset by two separate $100.00 account credits Xfinity applied on 2026-10-13, netting to $76.26.
> A separate Xcel Energy "Final Bill" of $8.77 (usage ending 2026-10-02) is excluded.

## Running total (August through November 2026)

- **Combined total:** $8,592.77
- **Each person's share (50/50):** $4,296.39 (exact half is $4,296.385)

## How this updates

A scheduled monthly task scans Gmail on the 8th of each month for the latest bill/payment
confirmation from Xfinity, Xcel Energy, and Domuso, appends a row per vendor to
`expenses.csv`, regenerates this summary, and emails the totals and split to both
franelpana@gmail.com and libskee@gmail.com.
