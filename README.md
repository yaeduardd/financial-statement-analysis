# Financial Statement Analysis

A standalone AI skill for turning company financial statements and notes into a traceable analysis of performance, financial position, cash generation, and reporting quality.

## How companies can use it

- **Finance and FP&A teams** can review period-over-period performance, explain changes in margins and working capital, and prepare a first draft of a management briefing.
- **Treasury and credit teams** can assess whether cash generation and available liquidity cover debt maturities and commitments.
- **Corporate development and investor relations teams** can compare peers, document differences in accounting policies or business mix, and prepare follow-up questions.
- **Bank and insurance analysts** can interpret disclosed capital, profitability, loan quality, and underwriting metrics. The skill also includes guidance for lessors and pension funds.

## What the skill does

- Reconciles the balance sheet and cash movements using a rounding tolerance based on the precision of the reported figures.
- Applies trend and common-size analysis, financial ratios, and DuPont decomposition. It specifies how to handle missing data, proxies, and denominators that make a ratio misleading.
- Uses the notes to investigate signals such as rising receivable days, unusual items, or persistent gaps between earnings and operating cash flow.
- Produces a report with a conclusion, supporting calculations, filing references, limitations, and follow-up questions. It calls for checking official accounting requirements applicable to the reporting period when a conclusion depends on them.

## Quick start

Open [SKILL.md](./SKILL.md) or add it to an agent that supports Markdown skills. Provide the company's financial statements and notes, the periods to compare, and the decision or question the analysis should support. Comparable prior-period filings and peer disclosures help when the task involves trends or benchmarking.

Example prompt:

> Use the financial statement analysis skill to compare the latest two annual reports. Explain what drove changes in operating margin, working capital, and operating cash flow. Cite the relevant filing pages or notes, show the calculations, and flag any missing inputs.

The skill is self-contained in Markdown and requires no Python, Excel, or external packages. Results depend on the quality and completeness of the source data. Use the analysis as a starting point for review, especially for material adjustments or conclusions that depend on accounting or regulatory requirements. The banking section uses disclosed loan-quality metrics.

## Example screenshots

<img src="images/scope.png" alt="Financial statement analysis screenshot 1" width="380">

<img src="images/example-output.png" alt="Financial statement analysis screenshot 2" width="380">

## How it was developed

I defined the scope and requirements. The skill was drafted and refined with AI assistance after reviewing professional financial analysis literature to identify relevant concepts and checks. The instructions, report template, and synthetic example were written for this project. The underlying methods, including common-size analysis and DuPont, are standard financial analysis techniques.

For company-specific analyses, cite the financial statements, notes, and applicable official standards that support the findings.
