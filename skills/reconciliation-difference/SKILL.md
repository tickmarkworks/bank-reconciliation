---
name: reconciliation-difference
description: Use when a bank or credit card reconciliation shows a discrepancy or a difference that isn't zero, is off by an amount, or doesn't match the bank statement, and the user can't find where the difference comes from.
---

# The reconciliation difference isn't zero

This skill works through a reconciliation discrepancy with the paired reconciliation calculator: `reconciliation_math_check`, `reconciliation_difference_calculator` and `reconciliation_guide_steps`.

## Ask for typed numbers only

Ask the user to type the numbers. Never ask for a file, a screenshot or an export. If the user pastes a list or shares a screenshot anyway, take only the amounts, dates and row numbers from it: never pass names, memos, payees or account numbers to the calculator.

Ask for:
1. The difference the reconcile screen shows, or both balances: the statement's ending balance and the QuickBooks balance for the same date.
2. The lines in question: uncleared items, statement lines not yet ticked, or amounts the user suspects. For each line: a row number the user chooses, the side, the amount and, if known, the date.
   - Side: `statement` for a line on the statement that isn't in QuickBooks; `quickbooks` for a line in QuickBooks that isn't on the statement.
   - Sign each amount as it moves the account balance. Bank account: deposits and credits positive, payments, checks and withdrawals negative. Credit card: charges positive, payments and credits negative.
3. If they have them: the statement's beginning balance, total deposits (charges for a card), total payments and ending balance.

If the user knows the difference but has no lines yet, you can call the calculator with the difference alone for its hints while you ask for the lines. If there are more than 200 lines, ask the user to narrow them: the uncleared items only, or one date range.

## Run the checks in this order

1. **The four statement numbers first, when the user has them.** Call `reconciliation_math_check` with the statement's beginning balance, deposits (or charges, with `account_kind: credit_card`), payments and ending balance. If last month's ending balance is known, pass it as `previous_ending_balance`. A gap in the beginning balance points to a change in an earlier, reconciled month: continue with the `beginning-balance-off` skill.
2. **Then the lines.** Call `reconciliation_difference_calculator` with the difference (or both balances) and the lines. It lists single lines equal to the difference, lines at half of it (a sign entered backwards) and same-amount pairs (a possible duplicate). Pairs and three-line groups are counted; list them only if the user asks, by calling again with `list_groups: true`.
3. **Then the steps, for QuickBooks Online only.** If the user is on QuickBooks Online, call `reconciliation_guide_steps` with `topic: how-to-reconcile-quickbooks-online` and give the steps that fit what the calculator showed. For QuickBooks Desktop, Xero or other software, give the calculator's result and say that the tested steps are for QuickBooks Online.

## Present the results

- Give the candidates as the tool lists them, with their row numbers and amounts.
- Keep each tool's closing note word for word: the calculator's and the math check's. The calculator's says these are candidates, not the cause; the math check's says these are numbers to check, not the cause. Both say to check each one against the statement and QuickBooks before changing anything.
- Whenever you list possible causes or candidates, with or without a tool result, include this sentence word for word: "These are numbers to check, not the cause: check each one against the statement and QuickBooks before changing anything." If a tool's own closing note is already in your answer, that is enough.
- Keep every caution from the steps inside the step it belongs to.
- Give the link to the current guide that the steps tool returns, and its tested date.

## Never force a zero

Don't suggest a journal entry, a reconciliation discrepancy adjustment or any other entry to make the difference disappear. If the user is about to plug the difference, suggest finding the cause first: an adjustment hides the cause, and it comes back next month.
