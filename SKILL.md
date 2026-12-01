---
name: financial-statement-analysis
description: Analyze company financial statements and notes to explain performance, liquidity, solvency, cash generation, and reporting quality. Use for filing reviews, ratio and DuPont analysis, peer comparisons, and earnings-quality checks.
metadata:
  version: "1.5.2"
---

# Financial Statement Analysis

## Scope and evidence

Record entity, question, framework, jurisdiction, periods, currency, units, and consolidation scope. Default to historical performance. Use comparable periods, flag gaps that could alter conclusions, and select metrics by business model.

Use filed statements and notes. Review the audit opinion, management discussion, and policy, debt, commitment, and segment disclosures. Identify and use restated comparatives when available. Trace material figures to filing, period, statement or note, page or section, and original label. Verify ambiguous signs, units, and columns.

**Accounting standards.** Verify recognition, measurement, presentation, and classification against authoritative rules for the framework, jurisdiction, and reporting period. Check effective dates and transition rules. Consult the IFRS Foundation, FASB Codification, or applicable regulator or standard setter. Cite the verified standard and paragraph. Mark claims unverified if authoritative text is unavailable.

## Read and reconcile

1. **Income statement.** Explain material changes in sales, costs, operating margin, and net income. Trace volume, price, mix, FX, and acquisitions where supported. Review recognition policies, unusual items, discontinued operations, and basic and diluted EPS as relevant. For material tax effects, use the tax note to bridge the effective rate to the statutory benchmark, distinguish recurring and discrete drivers, and compare current and deferred tax expense with cash taxes paid, accounting for timing and scope.
2. **Balance sheet.** Review working capital, available cash, asset measurement, equity, maturities, and commitments. Trace material receivable, inventory, goodwill, and liability movements to notes. Identify FX, acquisitions, and other noncash effects.
3. **Cash flows.** Identify material operating (CFO), investing (CFI), and financing (CFF) flows, including working capital, capex, and acquisitions. Use the earnings-to-CFO bridge below. Check interest and dividend classifications before peer comparisons.
4. **Validate.** Check assets = liabilities + total equity, including noncontrolling interests. Verify subtotals. Bridge opening to closing cash using signed CFO, CFI, CFF, FX, and other disclosed items. Tie closing cash to the balance sheet using the filing’s cash definition or reconciliation. Resolve or flag material differences and withhold affected metrics.

**Rounding tolerance.** Use the filing’s convention and highest available precision. For inputs and totals independently rounded to the nearest displayed unit, sum half of each displayed unit on a common scale. For assets, liabilities, and equity each rounded to the nearest million, the bound is 1.5 million. Record the difference and bound. Flag differences within the bound as consistent with rounding and investigate larger ones. Disclose assumptions and mark results provisional if the convention is unclear.

## Calculation rules

Keep full precision until presentation. Use comparable opening and closing averages for flow-to-balance ratios. If opening data are missing, disclose an ending-balance proxy and its limitations or show N/A. Match period lengths, currency, units, signs, and ownership scope. Label proxies and annualization. Use N/A for missing inputs and N/M for zero or economically meaningless denominators. Explain material negative or near-zero bases.

| Measure | Formula and convention |
| --- | --- |
| Horizontal change | Current minus prior. Divide by prior for growth when the base is positive and the result meaningful. For zero, negative, or sign-changing bases, show absolute change and direction. Show margin changes in percentage points. |
| Vertical common size | Income statement line / revenue. Balance sheet line / total assets. State the base for any cash-flow common-size presentation. |
| Margins | Gross profit, operating income, or net income / revenue. Label the earnings scope. |
| Current and quick ratios | Current assets / current liabilities. Quick ratio = (unrestricted cash and equivalents + liquid short-term investments + net trade receivables) / current liabilities. |
| Inventory and receivables turnover | Cost of sales / average inventory. Net credit sales / average trade receivables. Label net revenue as a proxy if appropriate and credit sales are unavailable. |
| Cash conversion cycle | Inventory days + receivable days − payable days. Days = actual period days / applicable turnover. Payables turnover = credit purchases / average trade payables. Label any defensible cost-of-sales proxy. |
| Debt/equity and interest coverage | Interest-bearing debt / corresponding period-end equity. State how leases are treated. Coverage = EBIT / positive gross interest expense. Define EBIT and explain any proxy. |
| ROA and ROE | ROA = net income / average total assets. ROE = earnings available to common shareholders / average common equity of the same ownership scope. |
| Three-factor DuPont ROE | (Common earnings / revenue) × (revenue / average total assets) × (average total assets / average common equity). Verify that the unrounded product ties to the direct ROE. |
| Operating cash after capex | CFO − cash capex, entering capex as a positive outflow. Specify what capex includes and label the measure explicitly. |

Independently verify arithmetic, signs, units, and denominators. Show material formulas, inputs, and sources. Compare history and peers with similar activities and operating models. Account for seasonality, policies, period length, and business mix. For example, distinguish lower input costs from a change in segment mix when explaining higher margins.

## Sector analysis

Use sector disclosures to choose metrics. Record the definition, reporting date, consolidation scope, and regulator where relevant. Verify applicable requirements and entity-specific buffers before judging regulatory headroom.

| Sector | Measures and interpretation |
| --- | --- |
| Banks | Net interest margin = net interest income / average interest-earning assets. Compare on a consistent annualization basis. Where applicable, CET1 ratio = regulatory Common Equity Tier 1 capital / risk-weighted assets. Use disclosed liquidity coverage ratios on a comparable reporting basis. Explain changes using funding costs, asset yields, deposit mix, capital movements, and changes in risk-weighted assets. |
| Property and casualty insurers | Combined ratio = loss ratio + expense ratio, using the issuer’s disclosed definitions and consistent reinsurance and accounting bases. Explain changes using claims, expenses, catastrophe losses, and prior-year reserve development. |
| Life insurers and other insurers | Review capital coverage, investment risk, and the timing of asset and liability cash flows. Under Solvency II, where applicable, SCR coverage = eligible own funds covering the Solvency Capital Requirement / that requirement. Compare on a consistent basis, including the use of transitional measures. |

### Bank efficiency, funding, and returns

- **Cost-to-income** = operating expenses / operating income before credit impairment, using the bank's definition of income for this measure. Identify material exclusions from adjusted measures.
- **Loan-to-deposit** = customer loans / customer deposits at period end. State whether loans are gross or net and use a common scope across periods.
- **Return on tangible equity (ROTE)** = profit attributable to ordinary shareholders / average tangible common equity. Reconcile tangible equity to common equity using the disclosed deductions, including goodwill and other intangible assets where applicable. State the annualization convention and distinguish reported from adjusted returns.

### Bank loan quality from disclosures

Use the credit-risk note, allowance reconciliation, and prudential disclosures. Match the loan perimeter and date across inputs. Keep on-balance-sheet loans and off-balance-sheet commitments identifiable.

| Measure | Calculation and interpretation |
| --- | --- |
| Non-performing loan ratio (NPL) | Gross non-performing loans / gross loans on the same basis. Use the applicable reported or regulatory NPL definition. |
| NPL allowance coverage | Loss allowances attributable to the NPL numerator population / gross NPLs. Identify broader allowance or collateral-inclusive measures separately. |
| Cost of risk | Net loan impairment charge for the period / average gross loans of the same scope. Show in basis points, state any annualization, and label releases as negative charges. |
| IFRS 9 loan stage mix | Gross loans in each stage / total gross loans in the same staged population. Under the general model, Stage 1 uses 12-month expected credit losses (ECL), Stage 2 uses lifetime ECL following a significant increase in credit risk, and Stage 3 covers credit-impaired loans with lifetime ECL. Identify purchased or originated credit-impaired loans and other separately disclosed exposures in the reconciliation. |

Tie stage balances back to the disclosed total and investigate material differences in scope. Preserve the distinction between regulatory NPLs and accounting Stage 3. Compare changes by segment where disclosed. Review movements for stage transfers, originations, repayments, write-offs, and changes in assumptions where available. Infer migration rates only from disclosed transfer data with a matching denominator.

### Life insurance new business and embedded value

- **Value of new business (VNB)** estimates the economic value generated by policies written in the period under the insurer's assumptions. For new business margin, divide VNB by the insurer's stated volume measure, such as annual premium equivalent or annualised new premiums, on a matching basis. Compare margins only when the denominator and methodology are comparable.
- **Embedded value (EV)** estimates the value of business already in force and associated net assets under the disclosed method. When components are available, reconcile adjusted net assets plus the value of in-force business to reported EV using the issuer's treatment of risk and capital costs. Explain changes using the EV bridge, including new business, experience, assumption changes, and capital movements. Cite material sensitivities and distinguish EV from book equity and market value.

### Leasing companies and pension funds

- **Lessors.** Use the issuer's lease classification. For finance leases, review the maturity, arrears, allowance, and residual-value exposure of the net investment in leases. For operating leases, review utilization, rental yield on a stated asset base, depreciation, and residual-value assumptions. Compare expected collections with funding maturities and identify refinancing gaps.
- **Pension funds.** For defined benefit plans, compare plan assets with obligations on the same valuation basis and date. Report both assets / obligations and the surplus or deficit. Explain movements using contributions, benefits, asset returns, and assumption changes. For defined contribution funds, review net flows, investment performance after fees, costs, and liquidity. Use the disclosed benchmark and measurement period.

## Apply the analysis

Connect performance to profitability, asset use, leverage, and cash generation. For credit, assess cash generation and available liquidity against maturities and commitments. For forecasting, document sales, margin, working capital, and capex assumptions and show sensitivity to material drivers. If a linked forecast is requested, derive working capital from explicit activity assumptions and reconcile projected cash and equity across statements.

Make material comparability adjustments only when evidence supports them. Show reported and adjusted results side by side with a sourced bridge, rationale, and effects across statements, including taxes where applicable. If the amount cannot be supported, describe the comparability limitation.

### Reporting and earnings quality

Assess faithful reporting and earnings persistence. Investigate earnings–CFO gaps, receivables outpacing sales, inventory outpacing sales or cost of sales, changes in capitalization or estimates, recurring unusual items, and CFO supported by delayed payments. For material signals, cite evidence, test plausible business explanations, and identify follow-up. Compare receivable days with payment terms and allowance trends. Test inventory buildup against volumes, mix, planned stocking, and turnover. Estimate the impact of changed estimates from disclosed quantities where possible and label it as an estimate.

Compare consolidated net income and CFO on a consistent basis over several periods. Use the disclosed reconciliation if available to break down net income − CFO into noncash items, working-capital timing, classification changes, and unusual events. Check notes for gaps that narrow, persist, or reverse.

**Synthetic example.** Revenue goes from 100 to 110 and average trade receivables from 15 to 22 across two 365-day periods. Using disclosed revenue as a proxy for credit sales, receivable days rise from 54.8 to 73.0. Check customer mix, terms, acquisitions, and overdue balances before judging collections or reporting quality.

## Report template

- **Scope and answer** — [Company, framework, periods, currency and units, question, conclusion and strongest evidence]
- **Drivers** — [Sales and margins, working capital or leverage, earnings-to-cash bridge]. Distinguish reported facts, calculations, management explanations, and analyst inferences.
- **Limits and follow-up** — [Material reconciliation exceptions, data gaps, comparability limits, unverified standards claims, and evidence that could change the conclusion]

Present key figures and ratios with units and comparators. Show reported and adjusted values where used. Add columns for further comparable periods.

| Metric or check | Prior | Current | Change or difference | Filing and page or note |
| --- | --- | --- | --- | --- |
| [Metric / balance sheet or cash reconciliation] | [Value] | [Value] | [Value and units] | [Source] |

| Reporting-quality signal | Evidence | Plausible explanation | What to verify |
| --- | --- | --- | --- |
| [Signal] | [Source and observation] | [Explanation] | [Filing, note, or missing input] |
