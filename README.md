# Financial Performance & Cash Flow Dashboard

**Business Intelligence · Financial Analytics · Power BI**

Interactive financial reporting case study inspired by SGB Markt, a community-driven retail initiative in Utrecht, the Netherlands. The public dashboard uses **synthetic data only**.

<img src="https://m-muchlisin.github.io/portfolio-financial-dashboard.webp" alt="Power BI financial reporting dashboard with synthetic data" width="800">


## Business problem

Transaction spreadsheets alone make it difficult to monitor cash position, spending categories and changes in financial performance over time. The dashboard consolidates financial indicators into an interactive overview for non-technical stakeholders.

## Workflow

1. Standardize transaction records and dates in Excel.
2. Clean, categorize and transform records with Power Query.
3. Build a date-aware data model in Power BI.
4. Calculate income, expenditure, net cash flow, opening and closing balances, and growth with DAX.
5. Present monthly trends, expenditure breakdowns and transaction details using interactive visuals.

## Tools

Power BI · DAX · Power Query · Excel

## Illustrative data schema

The following example is newly generated, not the original transaction file.

| Date | Category | Flow | Amount (EUR) |
|---|---|---|---:|
| 2026-01-03 | Sales | Income | 200 |
| 2026-01-05 | Supplies | Expense | 65 |
| 2026-01-09 | Donation | Income | 45 |

A minimal example of a signed-flow cash balance calculation (adapt column names to your model):

```dax
Net Cash Flow =
SUMX(Transactions,
    IF(Transactions[Flow] = "Income",
       Transactions[Amount],
       -Transactions[Amount]))
```

This example demonstrates the logic only; it is not the original report's DAX measure.

## Decision value

- Monitor changes in liquidity and cash flow.
- Identify expenditure categories and periods of unusual spending.
- Make financial reporting easier to understand and maintain.

## Repository status and data confidentiality

This is a documented project case study with a public synthetic-data screenshot and illustrative schema. The original Power BI (.pbix) file and underlying organizational records are not included. Do not treat illustrative figures as actual SGB financial results. If a shareable synthetic .pbix becomes available, it can be added here.

## Further information

- [Portfolio case studies](https://m-muchlisin.github.io/data-analyst/)
- [Detailed project summary on Notion](https://app.notion.com/p/5bfdacad1ba28260986b81ae2020db2f)
- [Muchlis Muchlisin, PhD](https://github.com/m-muchlisin)
