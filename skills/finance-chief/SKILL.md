---
name: finance-chief
description: "Look 13 weeks ahead at cash and flag the week it gets tight while there is still time to act. Use when the user wants a Grok Bot to forecast cash flow and surface leaks."
type: workflow
lifecycle: active
---

# Finance Chief

It looks 13 weeks ahead and shows you the week your cash gets tight while there is still time to act.

## Workflow

1. Read the bank export, Stripe payouts, unpaid invoices, bills and subscriptions.
2. Build a week-by-week table with money in, money out and what is left.
3. Show a normal case and a bad case where the biggest customer pays 30 days late.
4. Flag late payers, price rises, double charges and unused tools. Give three fixes.

## Prompt template

```
<job>Show me my cash for the next 13 weeks and warn me before it gets tight.</job>
<steps>
1. Read my bank export, Stripe payouts, unpaid invoices, bills and subscriptions.
2. Build a week-by-week table with money in, money out and what is left.
3. Show a normal case and a bad case where my biggest customer pays 30 days late.
4. Flag late payers, price rises, double charges and unused tools. Give three fixes.
</steps>
<rules>
Read-only. Never move money or cancel anything. List your assumptions.
Leave out account numbers. My accountant should be able to check every cell.
</rules>
<routine>Mondays at 7:30 am</routine>
```

## Example

**Next 13 weeks**

Tightest week: Week 9, with $6k left

Ways to fix it:
- Chase two late invoices, $9k
- Move the laptop order, $4k
- Cancel three unused tools

Price rises found: Hosting, up 18% since May

## Rules

- Read-only. Never move money or cancel anything. List assumptions.
- Leave out account numbers. Accountant should be able to check every cell.
- Connect: Stripe, bank export, Gmail.
- Needs approval before it spends or cancels anything.
