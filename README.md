# Excel Financial Analysis

A practical Excel portfolio project for financial reporting, expense budget variance analysis, and two-way payment reconciliation. The workbook uses fictional business data for January–March 2026, in INR.

## Dashboard preview

![Excel dashboard showing budget, actual expenses, reconciliation exceptions, and monthly PivotTable](docs/dashboard.png)

## Workbook

[Download the Excel workbook](Excel_Financial_Analysis_Project.xlsx) and open it in Microsoft Excel.

| Worksheet | Purpose |
| --- | --- |
| Dashboard | Quarter summary, monthly comparison chart, reconciliation totals, and native PivotTable |
| Budget vs Actual | Budget, actual expense, variance amount, percentage, and overspend flags |
| Reconciliation | Match transactions by ID; detect missing records, duplicate IDs, and amount differences in both lists |
| Ledger | 24 fictional expense records |
| Bank | 24 fictional bank payments |
| START.HERE | Practice and refresh instructions |

## Sample results

- Total budget: ₹203,000
- Actual expenses: ₹204,300
- Overspend: ₹1,300 (0.6%)
- 22 ledger transactions matched; one missing bank payment and one amount mismatch.
- One bank-only payment.

## Excel skills demonstrated

- SUMIFS, COUNTIFS, IF and IFERROR
- Financial variance analysis and two-way reconciliation
- PivotTables, charts, Excel tables and conditional formatting

## How to use

1. Open the workbook in desktop Excel and review START.HERE.
2. Edit an amber budget cell to see variance and dashboard totals change.
3. Inspect reconciliation exceptions. For example, compare TX-014 in the ledger and bank.
4. Right-click the Dashboard PivotTable and choose **Refresh** after editing the ledger. Extend the formula ranges and pivot source if you add records beyond the supplied 24 rows.

This project contains sample data only, with no real customer or financial records. Formula recalculation and saved PivotTable structure were checked; desktop Excel PivotTable refresh should be verified locally.
