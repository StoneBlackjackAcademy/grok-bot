---
name: deal-coach
description: "Review every open deal, score its health, and flag which ones are going quiet while there is still time to save them. Use when the user wants a Grok Bot to prioritize sales pipeline and suggest next moves."
type: workflow
lifecycle: active
---

# Deal Coach

It reviews every open deal and tells you which one is going quiet while you can still save it.

## Workflow

1. Read the emails, call notes and CRM record for each open deal.
2. Check five things: the problem, the budget, who signs, the deadline and the next meeting.
3. Score each deal from 0 to 100. Use what the buyer did, not how hopeful the user sounds.
4. For the three most at risk, write the next move and the exact message or call opener.

## Prompt template

```
<job>Review my open deals and tell me where to spend my time this week.</job>
<steps>
1. Read the emails, call notes and CRM record for each open deal.
2. Check five things: the problem, the budget, who signs, the deadline and the next meeting.
3. Score each deal from 0 to 100. Use what the buyer did, not how hopeful I sound.
4. For the three most at risk, write the next move and the exact message or call opener.
</steps>
<rules>
Show the evidence behind each score. A missing answer counts as a risk.
Never change the CRM or contact a buyer without my yes.
</rules>
<routine>Mondays at 8:30 am</routine>
```

## Example

**Open deals · Monday review**

- **Northwind Studio** — $24,000 — Strong  
  Their CFO joined the email thread  
  Next move: Send the order form

- **Helios Freight** — $18,500 — Unsure  
  You have never met the person who signs  
  Next move: Ask Dana for an intro

- **Marlow & Co** — $31,000 — Going quiet  
  No reply for 16 days  
  Next move: Call, then offer a smaller first step

## Rules

- Show the evidence behind each score. A missing answer counts as a risk.
- Never change the CRM or contact a buyer without the user's yes.
- Connect: CRM, Gmail, call notes.
- Needs approval before it updates a deal.
