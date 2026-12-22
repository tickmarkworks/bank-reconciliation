---
name: beginning-balance-off
description: Use when a reconciliation's beginning, opening or starting balance is off or doesn't match last period's ending balance or the statement, often after a reconciled transaction was deleted, voided or edited.
---

# The beginning balance is off

This skill works through a beginning balance that no longer matches, with the paired reconciliation calculator: `reconciliation_math_check`, `reconciliation_difference_calculator` and `reconciliation_guide_steps`.

## Ask for typed numbers only

Ask the user to type the numbers. Never ask for a file, a screenshot or an export. If the user pastes a list or shares a screenshot anyway, take only the amounts, dates and row numbers from it: never pass names, memos, payees or account numbers to the calculator.

Ask for:
1. This period's beginning balance and last period's ending balance (and the amount QuickBooks says the beginning balance is off by, if it shows one).
2. If they have them: the statement's total deposits (charges for a card), total payments and ending balance.
3. The transactions QuickBooks lists as changed since they were reconciled (the discrepancy report shows them). For each one: a row number the user chooses and its amount, worked out as **the reconciled amount minus the amount now**, with deposits (charges for a card) positive and payments negative:
   - deleted, voided or un-reconciled: the reconciled amount (a deleted 180.00 deposit is 180.00; a deleted 50.00 payment is -50.00);
   - edited: the reconciled amount minus the current amount (a deposit edited from 100.00 to 80.00 is 20.00);
   - added with a date before the last reconciliation: minus its amount (a 60.00 deposit added is -60.00).

If there are more than 200 changed transactions, ask the user to narrow them to one date range.

## Run the checks in this order

1. **Compare the balances.** If the user gave the statement's payments and ending balance, call `reconciliation_math_check` with the beginning balance, `previous_ending_balance`, the deposits (or charges, with `account_kind: credit_card`), payments and ending balance; never guess any of them. If they're missing, the math check can't run: give the gap between the two balances yourself (this period's beginning minus last period's ending) and go on to step 2.
2. **Match the changes to the gap.** Call `reconciliation_difference_calculator` with `difference` set to this period's beginning balance minus last period's ending balance, and each changed transaction as a line with side `quickbooks` and the amount worked out above. It lists a single change, a change at half the gap, or a same-amount pair that explains it, and counts larger groups (list them only if the user asks, with `list_groups: true`). If the first call lists no single change, call it once more with the opposite sign of the difference, and tell the user both signs were checked.
3. **Then the steps, for QuickBooks Online only.** If the user is on QuickBooks Online, call `reconciliation_guide_steps` with `topic: fix-beginning-balance-discrepancy` and give the steps that fit. For QuickBooks Desktop, Xero or other software, give the calculator's result and say that the tested steps are for QuickBooks Online.

## Present the results

- Give the candidates as the tool lists them, with their row numbers and amounts.
- Keep each tool's closing note word for word: the calculator's and the math check's. The calculator's says these are candidates, not the cause; the math check's says these are numbers to check, not the cause. Both say to check each one against the statement and QuickBooks before changing anything.
- Whenever you list possible causes or candidates, with or without a tool result, include this sentence word for word: "These are numbers to check, not the cause: check each one against the statement and QuickBooks before changing anything." If a tool's own closing note is already in your answer, that is enough.
- Keep every caution from the steps inside the step it belongs to, including who can view and edit reconciliations and saving the reports before undoing anything.
- Give the link to the current guide that the steps tool returns, and its tested date.

## Never force a zero

Don't suggest a journal entry, a reconciliation discrepancy adjustment or any other entry to make the gap disappear. If the user is about to plug it, suggest finding the cause first: an adjustment hides the cause.
