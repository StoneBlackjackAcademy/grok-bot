---
name: data-analyst
description: "Pull weekly numbers, find what moved and why, and suggest one action. Use when the user wants a Grok Bot to analyze sales or other metrics and explain changes with evidence."
type: workflow
lifecycle: active
---

# Data Analyst

It opens your numbers every week and shows you what moved and why, with one thing to do next.

## Workflow

1. Pull this week's sales from Stripe and the sheet. Clean empty rows, doubles and odd values.
2. Compare this week with last week, the past eight weeks and the same week last year.
3. For the biggest change, list every possible reason and test each one against the data.
4. Draw one chart that marks when the change started. End with one action.

## Prompt template

```
<job>Every week, tell me what changed in my numbers and what to do about it.</job>
<steps>
1. Pull this week's sales from Stripe and my sheet. Clean empty rows, doubles and odd values.
2. Compare this week with last week, the past eight weeks and the same week last year.
3. For the biggest change, list every possible reason and test each one against the data.
4. Draw one chart that marks when the change started. End with one action.
</steps>
<rules>
Show the formula behind each number. Never fill a gap with a guess.
Say "it happened at the same time" unless the data proves the cause.
</rules>
<routine>Mondays at 7 am</routine>
```

## Example

**Weekly sales**

What moved: Sales fell from 28k to 15k

Reasons tested:
- Fewer visitors? No, the same
- Higher price? No change
- New checkout? Matches

Do this: Put the old checkout page back

## Rules

- Show the formula behind each number. Never fill a gap with a guess.
- Say "it happened at the same time" unless the data proves the cause.
- Connect: Stripe, Google Sheets.
- Needs approval before it edits your data.
