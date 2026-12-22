# Bank Reconciliation Discrepancy Workflows

Two workflows for bookkeepers whose bank or credit card reconciliation won't come out right, paired with the free Bank Reconciliation Difference Calculator connector from Tickmark Works.

- **reconciliation-difference**: the reconciliation shows a discrepancy, or a difference that isn't zero, and you can't find where it comes from. Claude asks for the difference and the lines in question, checks the statement's four numbers, lists single lines that equal the difference, lines at half of it (a sign entered backwards) and same-amount pairs (a possible duplicate), and gives tested QuickBooks Online steps.
- **beginning-balance-off**: the beginning, opening or starting balance no longer matches last period's ending balance, often after a reconciled transaction was deleted, voided or edited. Claude compares the two balances, matches the changed transactions to the gap, and gives tested QuickBooks Online steps for the discrepancy report.

The results are candidates, not the cause: check each one against the statement and QuickBooks before changing anything. The workflows never suggest an entry to force the difference to zero.

## What it sends, and where

The workflows use one remote connector, `https://mcp.tickmarkworks.com/mcp`, with three read-only tools:

| Tool | What it does |
|---|---|
| `reconciliation_math_check` | Checks beginning balance, cleared deposits (or charges) and cleared payments against the ending balance, and compares the beginning balance with last period's ending balance. |
| `reconciliation_difference_calculator` | Lists which typed amounts add up to the difference. |
| `reconciliation_guide_steps` | Returns the steps from two of our guides, with the date they were tested and a link to the current guide. |

Only the numbers you type are sent: amounts, dates and row numbers. No names, memos, payees or account numbers, no files, and nothing is read from QuickBooks. The connector does the arithmetic and keeps none of the numbers. Use is counted by tool, outcome, protocol version, client type (from a fixed list) and guide topic only. Privacy: https://tickmarkworks.com/privacy/#reconciliation-calculator

The plugin contains no code: two skill files and the connector address.

## Support

support@tickmarkworks.com · https://tickmarkworks.com/reconciliation-calculator/

Not affiliated with or endorsed by Intuit Inc. QuickBooks is a trademark of Intuit Inc.

License: MIT.
