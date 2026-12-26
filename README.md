# Havells India: Dealer Receivables Analysis

> **Simulated data.** Independent case study with 12 fictional dealers, 360 invoices and 320 bank receipts (April to November 2026). These are not Havells records, and there is no affiliation with Havells India.¹

**Status:** Aug 2026 – Present | Phase 1 Complete, Phase 2 In Progress

**Live dashboard:** https://kundanar23-fa.github.io/Havells-Dealer-Receivables-Analysis/

![Dashboard](screenshot.png)

## Position as of 30 Nov 2026

| Metric | Value |
|---|---|
| Invoiced | ₹11.18 Cr |
| Applied receipts | ₹9.00 Cr (90.6% of receipts auto-matched, by count) |
| Unresolved cash | ₹61.4 L across 30 receipts |
| Net open | ₹2.18 Cr (48-day simulated DSO) |
| Total overdue | ₹81.4 L, of which ₹37.8 L (46%) is aged 90+ days |
| Payment exceptions | 28 invoices: 9 short-paid, 10 over-paid, 9 duplicate |

## Management takeaways

1. **Apply cash before chasing dealers.** With ₹61.4 L unresolved, some invoices shown as overdue may already be paid.
2. **Escalate the oldest balances.** Nearly half of overdue value is more than 90 days past due.
3. **Focus on four accounts.** Sharma, Verma, Iyer and Reddy hold about 60% of overdue and should be on dated payment plans.

## Method

- A receipt is matched when its narration carries an invoice number that belongs to the same dealer. All other receipts are held as unresolved.
- Invoices are classed as Matched (within ₹1), Not due, Overdue, Short paid, Over paid or Duplicate.
- Credit term is 30 days. Ageing is counted in days past the due date.
- DSO = net open ÷ invoiced × 244 days.
- Two control checks, both zero: bank receipts = applied + unresolved, and invoiced − applied = net open.

## Files

- `reconciliation.xlsx`: Summary, Invoices, Receipts and Unresolved_Review sheets
- `index.html`: self-contained interactive dashboard

## Roadmap

**Phase 1: Completed**
- Automated Excel AR reconciliation workbook with live formulas and dual control checks
- Interactive executive receivables dashboard with dynamic filtering, rule-based view summaries and CSV export

**Phase 2: Currently in progress**
- Matching the 30 unresolved bank receipts (₹61.4 L)
- Building a 13-week rolling collections forecast
- Drafting a one-page management collections memo

---

¹ Havells India's year-end receivable days were 21.1 (FY25) and 12.8 (FY26), calculated as consolidated current trade receivables ÷ revenue × 365 ([NSE filing](https://nsearchives.nseindia.com/corporate/HAVELLS1_22042026143006_Results_plus_Outcome_BM_22042026.pdf)). The simulated DSO here is not comparable with these figures.
