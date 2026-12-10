# Data Room Ingestion, Bank-Statement P&L Reconstruction, Revenue Triangulation & Labor Audit

This companion reference governs **Stages 1 through 4** of `dataroom-financial-diligence`. Throughout, a boutique fitness studio / gym acquisition illustrates concrete arithmetic and failure modes; apply the identical ledger discipline to any operating SMB or lower-middle-market business (clinics, home services, salons, dental/vet practices, B2B agencies, specialty retail, or light industrial shops).

---

## 1. Stage 1 - Data Room Ingestion & Document Completeness Matrix

Before extracting a single P&L number, map the entire data room (Google Drive tree, local folder, or virtual data room index) into seven required document classes and score completeness across the target analysis window (standard: trailing 24 months `T24M` plus YTD; minimum acceptable for `HIGH` confidence: 24 continuous months).

### 1.1 Seven Required Document Classes

| Class | Target Artifacts | Required Granularity | Primary Fraud / Error Risk Caught |
|---|---|---|---|
| 1. Bank & Card Statements | Operating checking, savings, merchant reserve, and business credit card PDFs/CSVs | All 24-36 consecutive monthly statements, all pages | Phantom revenue, unrecorded cash expenses, owner personal spend, undisclosed debt |
| 2. Seller P&L & Tax Returns | Monthly & annual P&L (QuickBooks/Xero), Balance Sheet, Federal Tax Returns (1120-S / 1065 / Sch C) | Monthly P&L for `T24M` + 2-3 full tax years | Cash vs. accrual distortion, unreported revenue, tax-vs-book gaps |
| 3. Billing / Membership / POS Exports | Mindbody / Mariana Tek / ClubReady / Stripe / Square / Toast / CRM exports | Active roster by tier, monthly MRR/sales log, freezes, promos, refunds, drop-ins | Inflated member counts, expired trials counted as active, deferred revenue liability |
| 4. Published List Pricing | Website pricing screenshots, rate cards, historical price-increase notices, promo flyers | Current + prior 24M tier rates, class packs, initiation fees, add-ons | Unexplained ARPU gap vs. list price, heavy off-sheet discounting |
| 5. Staff / Coach Schedules & Rates | Class/appointment schedules, shift rosters, instructor/technician pay rate sheets | Weekly session count, pay structure (per-class, hourly, salary, bonus), owner shifts | Unrecorded owner labor, rising wage pressure, off-books cash pay |
| 6. Payroll & Tax Filings | Gusto/ADP/Paychex registers, quarterly Form 941, annual W-3, 1099-NEC summary | Period-by-period gross pay, employer taxes, owner W-2, contractor totals | Missing payroll tax burden, 1099 misclassification, cash-under-the-table staff |
| 7. Leases, Insurance & Contracts | Commercial lease + amendments, CAM reconciliations, GL/workers' comp policies, SaaS/vendor invoices | Base rent, NNN/CAM, annual escalators, remaining term, assignment clause, material vendor rates | Above-market renewal cliff, landlord change-of-control veto, undisclosed equipment liens |

### 1.2 Mandatory Completeness Flags

Inspect every file before analysis and log four explicit flags in the **Data Room Completeness Matrix**:

1. **Missing Months / Broken Continuity:** Check ending balance of Month `M` equals beginning balance of Month `M+1` on every bank account. Any skipped statement or balance discontinuity blocks a `HIGH` confidence rating until supplied.
2. **Scanned / Image-Only PDFs (OCR Required):** Flag non-selectable PDFs (common on older bank statements, handwritten invoices, and signed leases). When running OCR or vision extraction, verify OCR accuracy by checking the bank statement identity:
   ```
   Beginning_Balance + Total_Credits - Total_Debits = Ending_Balance
   ```
   If the parsed transaction sum does not equal the statement summary to the penny (`$0.00` delta), do not trust the line extraction until corrected.
3. **Commingled Accounts:** Flag bank accounts or credit cards containing personal household activity, other LLCs/locations operated by the seller, or cash deposits without deposit-slip support. Separate non-business transfers explicitly; if >15% of deposits are commingled without line-item provenance, cap Revenue Confidence at `LOW`.
4. **Accounting Basis Mismatch:** Note whether Seller P&L is cash-basis or accrual-basis (e.g., annual prepaid memberships recognized immediately vs. deferred over 12 months).

---

## 2. Stage 2 - Cash-Basis P&L Reconstruction & Seller P&L Variance Diff

Never edit or "adjust" the seller's P&L first. Build an independent **Bank-Reconciled Cash-Basis P&L** directly from bank and business credit-card statements, then diff it against the seller's P&L.

### 2.1 Deposit & Disbursement Classification Rules

Classify 100% of bank inflows and outflows into Operating vs. Non-Operating buckets so every dollar on the statement is accounted for:

| Statement Flow | Include in Cash-Basis P&L (Operating) | Exclude from Cash-Basis P&L (Non-Operating / Balance Sheet) |
|---|---|---|
| **Deposits (Inflows)** | Merchant processor settlements (Stripe, Mindbody, Square, Clover), ACH membership drafts, verified POS cash deposits, corporate/insurance reimbursements | Owner capital contributions, SBA/EIDL/LOC loan proceeds, equipment financing proceeds, internal transfers between company accounts, tax refunds (prior-year), security deposit returns, insurance casualty payouts |
| **Disbursements (Outflows)** | Rent & NNN/CAM, W-2 payroll & payroll taxes, 1099 contractor payments, utilities, insurance, marketing/ads, studio/operating supplies, software/POS fees, routine repairs & maintenance, merchant fees (if billed separately), professional fees (CPA/legal) | Owner draws / K-1 distributions, loan principal & interest payments (capture interest below EBITDA/SDE), capital expenditures / major leasehold improvements, personal expenses paid via business card/checking (track in Owner Add-Backs ledger), internal account transfers, credit-card bill payments (avoid double-counting when card line items are expanded) |

**Credit Card Expansion Rule:** When a business checking account pays a business credit card monthly (e.g., `$6,400` to Chase Ink), exclude the lump-sum checking transfer from operating expenses and instead classify the underlying credit-card statement transactions into their true expense categories (marketing, software, supplies, or personal owner spend). If credit-card statements are missing, keep the lump-sum payment as `Unclassified Card Spend (Operating Expense)` and refuse any personal add-back claim on that card.

**Gross vs. Net Merchant Deposit Rule:** Many POS/billing processors (Stripe, Square, Mindbody Payments) deposit funds **net** of processing fees (typically `2.5%-3.5%`), whereas seller P&Ls record **gross** revenue and a separate `Merchant Processing Fees` expense line. Always check monthly processor statements:
```
Gross_Operating_Revenue = Net_Bank_Merchant_Deposits + Withheld_Processor_Fees + Refunds_Netted
```
If the seller P&L is gross and bank deposits are net, reconcile both sides on a **Gross** basis (or explicitly show the `Merchant Fee Gross-Up` line in the variance bridge) so a 3% processor fee is never misdiagnosed as phantom revenue.

### 2.2 Period-by-Period Variance Diff & Materiality Thresholds

Compare Bank-Reconciled Cash P&L vs. Seller-Provided P&L for every month (`M1..M24`) and aggregate `T24M` (annualized) and `T12M`:

```
Revenue_Variance_Usd = Provided_Pnl_Revenue - Bank_Reconciled_Gross_Revenue
Revenue_Variance_Pct = Revenue_Variance_Usd / Bank_Reconciled_Gross_Revenue
Expense_Variance_Usd = Bank_Reconciled_OpEx - Provided_Pnl_OpEx
Net_Cash_Gap_Usd     = Provided_Pnl_Net_Income - Bank_Reconciled_Net_Cash_Income
```

**Mandatory Materiality Flags:**
- **Line / Monthly Flag:** Investigate and explain any single monthly revenue or expense line variance exceeding **`>= 2.0%` of period revenue** OR **`>= $1,000` absolute**.
- **Annual / SDE Flag:** Flag as a **Material QoE Exception** any cumulative 12-month revenue variance **`>= 3.0%`** OR any unexplained net-cash-flow gap **`>= 3.0%` of Reported SDE**.
- **Diagnose Variance Root Cause into 4 Buckets:**
  1. *Merchant Fee Gross-Up:* Bank net vs. P&L gross (non-cash-flow-impacting once matched on both revenue and expense).
  2. *Timing Difference:* Month-end settlement cutoff (e.g., Dec 30-31 card batch landing Jan 2), biweekly 3-paycheck months, prepaid annual insurance/rent, or annual prepaid membership cash collected upfront. Verify timing differences reverse in adjacent months (`M+1` / `M-1`).
  3. *Unrecorded Cash Expenses / Omitted Liabilities:* Bank disbursements missing from the seller P&L (e.g., unrecorded contractor Zelle payments, equipment leases coded to balance sheet, cash tips/bonuses). These directly **reduce** SDE.
  4. *Unexplained Revenue Overstatement / Unverified Cash:* Seller P&L exceeds bank deposits with no merchant-fee or timing explanation (e.g., uncollected accounts receivable, manual journal entries, or unbanked cash sales). Never pay a multiple on unbanked cash revenue.

### 2.3 Illustrative Variance Diff Table (Fitness Studio Example - T12M)

| Line Item (T12M) | Bank-Reconciled Cash | Seller Provided P&L | Variance ($) | Variance (%) | Diagnosis & QoE Impact |
|---|---|---|---|---|---|
| Gross Operating Revenue | $496,500 | $498,600 | +$2,100 | +0.4% | Net bank deposits ($482,400) + $14,100 withheld Stripe fees = $496,500; remove $2,100 unexplained Dec journal entry [1][2] |
| Rent & NNN / CAM | $108,000 | $108,000 | $0 | 0.0% | Reconciles to lease schedule ($9,000/mo) [1][7] |
| Staff & Coach Payroll | $146,800 | $139,200 | +$7,600 | +5.5% | $7,600 in Zelle/Venmo sub-coach payments omitted from P&L (deduct from SDE) [1][6] |
| Merchant & Software Fees | $23,400 | $23,400 | $0 | 0.0% | $14,100 withheld Stripe fees + $9,300 Mindbody/SaaS [1][2] |
| Marketing, Utilities & Other OpEx | $58,900 | $54,100 | +$4,800 | +8.9% | $4,800 studio maintenance coded to owner draw on P&L (deduct from SDE) [1][2] |
| **Operating Net Cash Income** | **$159,400** | **$173,900** | **-$14,500** | **-8.3%** | **Material QoE variance: use Bank-Reconciled $159,400 baseline** [1][2] |

---

## 3. Stage 3 - Bottoms-Up Revenue Triangulation & Confidence Scoring

A bank statement proves cash entered the account; it does not prove that cash came from sustainable customer demand rather than one-off prepaid bundles, gift-card spikes, or owner round-tripping. Build an independent **Bottoms-Up Revenue Model** from operational customer/membership exports and published pricing.

### 3.1 Bottoms-Up Revenue Formula

For recurring membership / subscription SMBs (e.g., fitness studio, car wash, SaaS/service retainers):
```
Gross_Tier_MRR = Sum_over_tiers (Active_Paying_Members_i * Published_Monthly_Price_i)
Net_Recurring_MRR = Gross_Tier_MRR
                    - Frozen_Member_Revenue_Loss
                    - Legacy_Grandfathered_Discount_Delta
                    - Promo_and_Intro_Offer_Discounts
                    - Mid_Month_Churn_and_Proration_Leakage
Monthly_Bottoms_Up_Revenue = Net_Recurring_MRR
                             + Drop_In_and_Class_Pack_Recognized
                             + Personal_Training_and_Ancillary_Add_Ons
                             + Retail_and_Initiation_Fees
                             - Refunds_and_Chargebacks
Annualized_Bottoms_Up_Revenue = Sum_{m=1..12} Monthly_Bottoms_Up_Revenue_m
```

For transactional / project SMBs (e.g., HVAC, dental, agency), substitute `Active_Paying_Members_i * Published_Monthly_Price_i` with `Completed_Jobs_or_Visits_i * Realized_Ticket_i`, verified against POS/invoice logs and published rate cards.

### 3.2 Illustrative Fitness Studio Bottoms-Up Build (Monthly Run-Rate -> T12M)

| Revenue Component | Active Count / Vol | Published / Avg Rate | Monthly Implied ($) | Annualized ($) | Source Proof |
|---|---|---|---|---|---|
| Unlimited Monthly Membership | 145 active | $189 / mo | $27,405 | $328,860 | Mindbody export + rate card [3][4] |
| 8-Class Monthly Membership | 62 active | $129 / mo | $7,998 | $95,976 | Mindbody export + rate card [3][4] |
| Less: Frozen Members (18 @ $15 hold fee vs $171 avg) | 18 frozen | -$156 / mo net | -$2,808 | -$33,696 | Freeze log [3] |
| Less: Founding & Promo Discounts (34 members) | 34 discounted | -$28 / mo avg | -$952 | -$11,424 | Contract ledger [3][4] |
| Drop-Ins & 10-Class Packs | 115 visits / mo | $31 / visit avg | $3,565 | $42,780 | POS pack sales log [3] |
| Personal Training & Retail Add-Ons | 61 sessions + retail | $85 / session + $990 | $6,175 | $74,100 | POS ancillary log [3] |
| **Implied Bottoms-Up Gross Revenue** | - | - | **$41,383** | **$496,596** | **+0.02% vs. Bank Gross ($496,500)** |

### 3.3 Three-Way Reconciliation & Revenue Confidence Rating

Compare all three revenue figures side-by-side (`Bank Operating Gross Revenue`, `Seller Provided P&L Revenue`, `Bottoms-Up Implied Revenue`) and assign a binding **Revenue Confidence Rating**:

| Rating | Quantitative & Evidentiary Criteria | Underwriting Action |
|---|---|---|
| `HIGH` | All three sources reconcile within `<= 3.0%` after documented merchant-fee and timing adjustments; `>= 24` continuous months of bank statements with `$0.00` balance-roll checks; verified POS/membership export and published rate card. | Full underwriting on reconciled cash baseline; standard SBA/acquisition terms. |
| `MEDIUM` | Variance between `3.1%` and `8.0%`, OR 1-2 missing statements / partially unitemized promo discounts where total unexplained variance is `< 10%` of Baseline SDE. | Underwrite on the **lowest** of the three revenue figures until seller resolves the gap; require closing condition verification. |
| `LOW` | Variance `> 8.0%`, OR `>= 3` missing bank statements, OR commingled accounts blocking deposit isolation, OR bottoms-up revenue materially below P&L without proof, OR material unbanked cash claims. | **Do not finance or close at headline price.** Demand full bank/POS proof pre-LOI, re-trade strictly to verified bank-supported revenue, or pass. |

---

## 4. Stage 4 - Staff / Coach Schedule & Pay-Rate Audit

Payroll is typically the largest controllable operating cost in service SMBs and the primary hiding spot for understated expenses (off-books contractor payments and uncompensated owner labor).

### 4.1 Implied Labor Build & Three-Way Payroll Reconciliation

1. **Map Every Scheduled Shift / Class:** Pull the weekly class/appointment schedule and front-desk/admin shift calendar across the trailing 12 months (accounting for seasonal schedule changes).
2. **Apply Contracted Pay Rates & Employer Burden:**
   - **Per-Class / Per-Session Pay:** `Weekly_Classes * Rate_Per_Class * 52 + Headcount_Tier_Bonus`
   - **Hourly / Salaried W-2 Staff:** `Weekly_Hours * Hourly_Rate * 52` (or annual salary)
   - **W-2 Employer Payroll Burden:** Add mandatory employer taxes and insurance: FICA (`7.65%`), FUTA/SUTA (`~0.8%-3.5%` up to state wage caps), workers' compensation (`~1.0%-3.5%` depending on class code), and any employer benefits. Total W-2 employer burden typically runs **`10.0%-15.0%`** above gross wages.
   - **1099 Contractor Misclassification Check:** If instructors/technicians work fixed studio-dictated schedules using company equipment and cannot subcontract, flag potential IRS/state misclassification risk and model a **`+12%` W-2 conversion sensitivity** on 1099 labor.
3. **Reconcile Against Bank & P&L:** Compare `Implied_Annual_Labor_Cost` vs. `Bank_Payroll_Disbursements` (payroll processor ACH debits + payroll tax debits + contractor checks/Zelle/Venmo) vs. `Seller_Pnl_Payroll`. Any shortfall where `Implied_Labor > Bank_Payroll` indicates either (a) off-books cash wages or (b) **unrecorded owner-worked shifts**.

### 4.2 Capacity Utilization & Owner-Worked Shift Replacement

Quantify operating leverage and transferability before building the SDE bridge:
- **Capacity Utilization (Fitness Studio Example):**
  `Utilization_Pct = Avg_Filled_Spots_Per_Class / Max_Station_Capacity`
  Report separately for **Prime-Time** (e.g., 6am-8am, 5pm-7pm weekdays) vs. **Off-Peak** windows, plus `Revenue_Per_Class` vs. `Coach_Cost_Per_Class` (`Class_Contribution_Margin`). High prime-time utilization (`> 85%`) signals pricing power or expansion constraint; low total utilization (`< 45%`) signals marketing/churn drag.
- **Unrecorded Owner-Worked Shifts (Replacement Labor Deduction):**
  Count every operational hour/class the seller currently performs (teaching classes, front-desk coverage, coaching, dispatching, bookkeeping). Price replacement labor at verified studio market rates plus W-2 burden:
  ```
  Replacement_Labor_Usd = (Owner_Classes_Per_Week * Market_Class_Rate * 52
                           + Owner_Admin_Hours_Per_Week * Market_Hourly_Rate * 52)
                          * (1 + Employer_Burden_Pct)
  ```
  *Example:* Owner teaches 10 classes/week (market rate `$45/class`) and covers 15 hrs/week front desk (market rate `$20/hr`), with `12%` W-2 burden:
  `((10 * $45 * 52) + (15 * $20 * 52)) * 1.12 = ($23,400 + $15,600) * 1.12 = $43,680/yr`.
  If the buyer plans to run semi-absentee, deduct the full `$43,680` from Baseline SDE. If the buyer plans to replace the owner full-time as an owner-operator, state the exact required buyer weekly hours (`25 hrs/wk`) explicitly next to Baseline SDE and show the absentee-adjusted EBITDA in parallel.
