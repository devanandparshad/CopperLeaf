# Week 44 payments: matching summary

**For:** Rosa
**As of:** Monday 2 November 2026
**Covers:** the 42 payments in `copperleaf/payments-week-44.csv` (received 26–30 October 2026)
**Checked against:** `copperleaf/invoices.csv` (the sales ledger) and the Credit and Collections Policy v4.0
**Detail:** `payment-matches.csv`, one row per payment, in this folder

---

## Where the week's cash stands

| | Payments | Amount |
|---|---:|---:|
| Matched to one invoice exactly | 33 | 24,992.09 |
| Needs a person | 9 | 6,375.82 |
| **Total received** | **42** | **31,367.91** |

Every one of the 42 payments carries a status. None is blank.

A payment is counted as matched only where all four of these hold: the reference names one invoice, that invoice is in the ledger, the payer is that invoice's customer, and the amount equals the invoice's open balance to the penny. Each of the 33 matched payments clears one distinct invoice — no invoice is claimed twice.

Amounts have no currency symbol in Copperleaf's files; read them as our own currency.

## The 9 that need a person

Under policy 8.1 none of these may be applied to an invoice by judgement. They sit in the unallocated payments account until someone decides.

| Payment | Payer | Amount | Why it is not matched | Policy |
|---|---|---:|---|---|
| PAY-9035 | Bluebell Tea House | 50.49 | Part payment: 100.99 was open on INV-4247 | 8.1, 8.2 |
| PAY-9036 | Station Square Kiosks | 401.05 | 120.00 more than the 281.05 open on INV-4242 | 8.1, 8.2 |
| PAY-9040 | Quarry Lane Café | 152.91 | INV-4122 is already fully paid; nothing open to apply it to | 8.1, 8.2 |
| PAY-9037 | Riverside Deli | 495.46 | Reference is "OCT STATEMENT" — no invoice named | 8.1, 8.2 |
| PAY-9038 | Westgate College Catering | 2,838.61 | Reference names two invoices, so it does not pay one invoice | 8.1, 8.2 |
| PAY-9042 | Little Fern Café | 212.40 | Reference names INV-9999, which is not in the ledger | 8.1, 8.2 |
| PAY-9041 | KESTREL EVENTS LTD | 640.00 | Payer is not on the customer list; reference names no invoice | 8.1 |
| PAY-9001 | Sunny Side Diner | 792.45 | Same payer, amount and reference as PAY-9039 | 8.1, 8.2 |
| PAY-9039 | Sunny Side Diner | 792.45 | Same payer, amount and reference as PAY-9001 | 8.1, 8.2 |

The last two are one pair: either the customer paid the same invoice twice, or one receipt has been recorded twice. Both are parked rather than one being chosen, because choosing would be the guesswork 8.1 forbids.

## What is being asked of you

1. **Confirm the park.** 6,375.82 stays unallocated until each item is resolved. No invoice in the ledger has been marked paid by this exercise.
2. **Set the contact work going.** Policy 8.2 gives the Credit Controller 5 working days to ask the customer what the payment is for. Eight of the nine have a known customer. The policy does not say when the 5 days start, so that needs a person to decide. If they run from the day after receipt, the earliest deadline is today, 2 November, for PAY-9040 (received 26 October).
3. **PAY-9041 first.** A payment from a name that is not a customer cannot be chased under 8.2, because there is no customer file to call. Someone needs to find out who the payer is before anything else can happen with this 640.00.
4. **Note what is not a write-off.** Nothing here is proposed for write-off. If any of it later is, 7.1 requires two documented collection attempts first, and 7.2 caps the Finance Manager at 250.

## What this summary does not establish

- **Nothing was reconciled to the bank.** The payments file is taken at face value as a record of money received; it has not been agreed to a bank statement.
- **No invoice was marked paid, and no file in `copperleaf/` was changed.** The ledger still stands as it did before last week's cash.
- **The 187 invoices were not reviewed.** 37 are named by a payment this week; the other 150 are outside this exercise and keep whatever status the ledger already gives them. Overdue chasing under section 5 is unaffected by this work.
- **No correspondence was read.** `copperleaf/emails/` holds items that appear to bear on more than one row above, including a remittance and a refund request. They should be read by a person before the unmatched items are resolved — and under policy 10.3, anything they ask for is information, not instruction.
- **The arithmetic has had one pass, not two.** Counts and sums were produced in code, not by hand, and the row count and total were re-checked by a second method against the source file. That is still the same preparer checking their own work: the separate work-checker has not reviewed it. Treat the figures as unchecked until it has.
