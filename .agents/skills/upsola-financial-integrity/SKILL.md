---
name: upsola-financial-integrity
description: Protect the correctness of Upsola's budget, cash-flow, savings, investment and net-worth calculations; use when changing financial logic, summaries, charts or transaction handling.
---

# Upsola Financial Integrity

## Core rule

Financial values must be traceable to user-entered records or clearly identified data sources. Never silently invent, infer, or fill missing financial facts.

## Calculation discipline

- Identify the source records, currency, period, sign convention, rounding rule, and treatment of pending items before changing a calculation.
- Keep calculations in precise numeric representations appropriate to the existing codebase. Avoid floating-point accumulation errors for monetary values; use integer minor units or a suitable decimal strategy where practical.
- Round only at defined presentation or accounting boundaries. Keep raw values available for subsequent calculations.
- Distinguish actual, planned, forecast, estimated, and manually entered values in both logic and presentation.
- Handle empty values, zero, negative values, refunds, reversals, transfers, and deleted records explicitly.
- Never count a transfer between a user's own accounts as income or expense unless the product's documented model explicitly says otherwise.
- Prevent duplicate counting when a repayment, refund, reimbursement, or investment contribution is represented by multiple records.
- Ensure totals reconcile with their component rows and that charts use the same source-of-truth calculations as summaries.

## Budget and cash-flow checks

- Keep income, expenses, transfers, refunds, and adjustments semantically distinct.
- Confirm period boundaries, date/time zones, recurring transaction rules, and treatment of transactions at month-end.
- Check that editing or deleting a transaction updates all dependent totals and visualizations.
- Verify that budgeted amounts are not presented as actual spending.
- Preserve historical periods when current records are edited, unless the product explicitly models retroactive changes.

## Savings and investments

- Distinguish deposits/contributions from market valuation changes, gains/losses, interest, dividends, fees, and withdrawals.
- Do not add an account balance and the same underlying holdings a second time in total wealth.
- Label prices and valuations with their source and timestamp when available.
- Do not present an estimate as a guaranteed return or a forecast as a realized result.
- Do not turn portfolio tracking into personalized investment recommendations.

## Required regression tests

For every changed financial rule, add or update tests covering at least the relevant cases:

- normal positive values and zero;
- negative values, refunds or reversals where applicable;
- empty/missing input;
- month or year boundary;
- edit and delete flows;
- duplicate or transfer scenarios;
- reconciliation of displayed totals against underlying records.

Use realistic fixtures, but do not copy real user financial data into tests, logs, screenshots, or commits.

## User-facing language

Use precise labels such as “saisi”, “estimé”, “prévisionnel” and “valorisation” where relevant. Never hide uncertainty or describe a calculated figure as verified when its inputs are incomplete.
