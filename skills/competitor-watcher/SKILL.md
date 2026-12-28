---
name: competitor-watcher
description: "Visit competitors' sites weekly, compare to last week, and report only what changed with what it could mean. Use when the user wants a Grok Bot to monitor rivals and surface actionable differences."
type: workflow
lifecycle: active
---

# Competitor Watcher

It opens your rivals' sites in its own browser every week and reports only what changed.

## Workflow

1. Open each pricing page, home page, job page and public review page in the browser.
2. Save a copy and compare it with last week. Skip small wording edits.
3. For each change, give the old version, the new version, the link and what it could mean.
4. End with one move the user could make this week, and one thing they should leave alone.

## Prompt template

```
<job>Every week, tell me what changed at these competitors: [names and websites].</job>
<steps>
1. Open each pricing page, home page, job page and public review page in your browser.
2. Save a copy and compare it with last week. Skip small wording edits.
3. For each change, give the old version, the new version, the link and what it could mean.
4. End with one move I could make this week, and one thing I should leave alone.
</steps>
<rules>
Public pages only. Never sign up, log in or pretend to be a customer.
Keep facts and guesses in separate columns. If nothing important changed, send one line.
</rules>
<routine>Mondays at 8 am</routine>
```

## Example

| Where       | Last week          | This week            | What it could mean              |
|-------------|--------------------|----------------------|---------------------------------|
| Pricing page| $49 a month        | **$39 a month**      | They need more sign-ups         |
| Job ads     | 1 sales role       | **4 sales roles**    | Going after bigger clients      |
| Reviews     | "Easy to set up"   | **"Support is slow"**| A chance to win their customers |
| Home page   | For freelancers    | **For agencies**     | Moving into your market         |

## Rules

- Public pages only. Never sign up, log in, or pretend to be a customer.
- Keep facts and guesses in separate columns.
- If nothing important changed, send one line.
- Connect: its own browser, Notion.
- Needs approval before messaging anyone.
