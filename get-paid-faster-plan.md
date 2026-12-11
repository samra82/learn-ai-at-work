# How Copperleaf could get paid faster

**For:** Amira, Owner · **Prepared from the Copperleaf files for:** Monday 2 November 2026  
**Decision requested:** approve the three actions at the end of this plan. Amounts below are in the invoice file's units; the files do not state a currency.

## Stage 1 — Requirements

**Question:** As of 2 November 2026, what should Copperleaf do to speed up collection of valid receivables, while following Credit and Collections Policy v4.0, resolving recorded receipts before chasing, and keeping all customer decisions with people?

**Done when:** Amira has a plan with (1) source-checked overdue balances and ages by customer, (2) evidence-based collection options, and (3) three actions with a named owner, start date, cost, risk, and a measure of whether each worked.

**Checks**

1. **Right:** Amira confirms this question and the 2 November snapshot in writing before the analysis is used for a decision.
2. **Answers the question:** The deliverable measures verified cash collection and payment timing; it does not treat a larger reminder count or an unposted payment as money collected.

## Stage 2 — Research, with cited sources

The Office of the Small Business Commissioner (OSBC) advises suppliers to send invoices promptly, include the purchase order number when one is needed, use the correct department or payment portal, request receipt acknowledgement, and check before a due date that payment is on track. These are suggestions to test at Copperleaf, not evidence that any one practice will produce a particular saving. [OSBC, “Getting invoices right”](https://www.smallbusinesscommissioner.gov.uk/help-and-guidance/all-advice/getting-invoices-right/) · [OSBC, “Building Good Payment Practice in Your New Business”](https://www.smallbusinesscommissioner.gov.uk/help-and-guidance/all-advice/building-good-payment-practice-in-your-new-business/)

Copperleaf's own policy sets its standard terms at 30 days from invoice date; reminders at 7, 21, and 35 days overdue; a final notice at 45 days; and a hold trigger when an invoice is more than 60 days overdue or the balance is over 10% above its limit. A person checks and sends each customer message; disputes are not chased while unresolved. (Policy v4.0 §§2.1–2.4, 4.1–4.4, 5.1–5.3, 6.1–6.2.) This plan does not propose different terms, automatic contact, or a discount.

**Checks**

1. **Right:** The two OSBC sources were opened; the claims above reflect their published guidance. The OSBC is a UK public body, so this is operational advice, not a claim about the law or a guarantee for Copperleaf.
2. **Answers the question:** The recommendations below use the guidance to test invoice completeness and timing, and Copperleaf policy for existing collection steps; they do not assume that Copperleaf has a missing PO, wrong recipient, or late invoice process.

## Stage 3 — Analysis of Copperleaf's files

**Method:** For each `Open` invoice in `copperleaf/invoices.csv`, calculate `amount − amount_paid`, and count days from `due_date` to 2 November 2026. Include positive balances with a past due date. Exclude records marked Paid and the disputed INV-4199. Group by current customer name in `customers.csv`. The aging bands below follow the policy's days-overdue measure.

| Ledger aging at 2 Nov 2026 | Open invoices | Gross balance in file units |
| --- | ---: | ---: |
| 1–30 days | 29 | 21,949.37 |
| 31–60 days | 7 | 8,264.29 |
| 61–90 days | 2 | 1,925.85 |
| Over 90 days | 0 | 0.00 |
| **Total past-due, non-disputed open ledger** | **38** | **32,139.51** |

| Customer (account) | Past-due invoices | Gross balance | Oldest past due |
| --- | ---: | ---: | ---: |
| Harbourline Hotels Group (C001) | 5 | 10,211.79 | 72 days |
| Westgate College Catering (C019) | 3 | 5,374.68 | 36 days |
| Maple Court Care Home (C024) | 2 | 3,023.83 | 16 days |
| Sunny Side Diner (C022) | 2 | 1,557.72 | 22 days |
| Ember Grill House (C017) | 1 | 1,467.27 | 43 days |
| Hilltop Golf Club (C021) | 2 | 1,447.56 | 10 days |
| Peppercorn Noodle Bar (C028) | 2 | 1,373.05 | 19 days |
| Brickyard Bistro (C004) | 1 | 1,271.27 | 33 days |
| Station Square Kiosks (C018) | 3 | 1,062.83 | 85 days |
| Riverside Deli (C010) | 3 | 902.98 | 45 days |
| Golden Crust Bakery (C011) | 2 | 875.59 | 4 days |
| Greenway Office Cafés (C029) | 1 | 773.06 | 5 days |
| Fig & Honey Patisserie (C025) | 2 | 708.88 | 8 days |
| Driftwood Beach Café (C020) | 2 | 656.11 | 11 days |
| Quarry Lane Café (C014) | 2 | 393.25 | 9 days |
| Seven Bridges Hostel (C030) | 1 | 341.14 | 19 days |
| Pocket Espresso Bar (C009) | 2 | 339.22 | 37 days |
| Morning Tide Coffee (C005) | 1 | 202.72 | 5 days |
| Little Fern Café (C002) | 1 | 156.56 | 11 days |

**Important limit on these figures:** 32,139.51 is the gross balance shown by the invoice ledger, not a verified amount still collectible. `payments-week-44.csv` contains receipts referencing invoices that the ledger still marks Open (for example, PAY-9016 references Station Square's INV-4118 for 511.09, while that invoice is 85 days past due in the ledger). The required confirmed allocation file, `step-07-month-end-setup/work/month-end/corrections.csv`, is missing; the 2 November report record says the run stopped before aging calculations. Therefore no payment-file receipt has been silently subtracted here, and the true current collectible balance by customer is **not known** until Ben verifies receipts and authorized allocations and Rosa clears the stage gate. INV-4199 is separately disputed for 1,084.06 and is excluded from the collection total; Ben must verify its dispute log.

**Checks**

1. **Right:** The listed balance is `amount − amount_paid` for qualifying invoice rows; invoice aging is `2 Nov 2026 − due_date`. I recomputed the customer and aging-band totals from the CSV with decimal arithmetic: 21,949.37 + 8,264.29 + 1,925.85 = 32,139.51. The separately received payment rows are not treated as confirmed allocations.
2. **Answers the question:** The snapshot names where the ledger shows the largest and oldest overdue balances, but flags the missing allocation record and the stopped run. It does not claim those amounts remain unpaid today or that a particular customer will pay sooner.

## Stage 4 — Synthesis: actions for Amira

Start with the decision: **approve a controlled, human-led collection and invoice-quality pilot, with no change to terms and no worker sending messages.** Each action begins after approval; the cost of staff time has not been priced.

| Action | Owner and start | Cost | Risk and control | How we will know it worked |
| --- | --- | --- | --- | --- |
| **1. Reconcile receipts before relying on the overdue list.** Have Ben match every week 44 receipt to current invoices and approved allocation evidence, investigate unmatched/duplicate/overpaid items under §8, and identify every invoice balance changed. Rosa names and records who may post ordinary receipts and confirm allocations, then clears the required review gate. | Ben, with Rosa; start the first working day after approval. Resolve the missing corrections record before the report is used. | Staff time; hours and any recovery amount are not known. Record actual time. | A wrong allocation could hide debt or prompt an improper chase. Ben checks source rows; unmatched amounts stay unallocated; no posting or allocation until the authorized person is confirmed. | 100% of week 44 payment rows are either supported by an authorized allocation record or assigned to a named person with a reason; every affected invoice balance ties to that record. Publish a new verified overdue total. |
| **2. Work the oldest and largest verified debts through the current policy.** After reconciliation, Ben checks and follows the approved reminder stage for each eligible invoice, prioritizing Harbourline (ledger shows 10,211.79, oldest 72 days) and then other verified aged balances. Ben reviews and sends all messages. He proposes any qualifying hold; Rosa decides it. If a Harbourline hold is approved, Rosa tells Amira the same day because its current limit is above 10,000. Keep disputed invoices out of reminders until settled. | Ben starts on the first working day after Action 1 produces a verified list; Rosa reviews hold candidates before action. | Staff time; no incremental monetary cost established. | Customer relationship and mistaken-chase risk. Recheck receipt, credit, and dispute status immediately before contact; follow §§5–6 and do not automate sending. | Track verified cash received against the opening verified overdue balance at 7 and 14 days; record the amount and share collected, plus eligible reminders completed and disputes/holds still open. Compare with the same measures for the prior 14 days where records exist; if no baseline exists, mark it not known. |
| **3. Test invoice submission quality on the next 20 invoices.** Ben records delivery-to-invoice time and checks whether each invoice went to the right payment recipient/portal, included any required PO number and payment terms, and received acknowledgement. Where records show a recurring gap, Rosa approves a small process change; Ben may also test a human pre-due check on a small customer group, using approved contact details and channels. The worker drafts nothing for customers unless separately authorized, and never sends. | Ben begins with the next 20 invoices after approval; Rosa reviews the findings before changing the process. | Staff time; hours and any system cost are not known. No new tool purchase is included. | A trial message could confuse a customer or conflict with policy. Ben checks every contact and message; use the existing 30-day terms and stop if the correct recipient or contact route is uncertain. | For the 20 invoices, report delivery-to-invoice time, correct-recipient/required-PO completeness, acknowledgement rate, and on-time payment rate. Compare with the prior 20 invoices if the same fields exist; otherwise establish this as the baseline and make no improvement claim yet. |

**Synthesis checks**

1. **Right:** Each action has an owner, start point, cost statement, risk control, and observable measure. Amounts and policy thresholds trace to Copperleaf's named files; outside practice claims link to the opened OSBC guidance.
2. **Answers the question:** The plan puts verified cash and the oldest/largest eligible debt first, then tests a preventive process. It gives Amira three decisions she can authorize without promising a result the current files cannot prove.

**Not known:** the currency, the verified collectible balance after week 44 receipts, the actual hours Copperleaf spends on collection, whether invoices currently have PO/recipient errors, and any expected improvement in payment speed. Do not count those as facts until measured.
