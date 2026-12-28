---
name: skill-builder
description: "Watch a task once, save the steps as a reusable skill, and schedule it to rerun. Use when the user wants to teach a Grok Bot a repeatable workflow by demonstration."
type: workflow
lifecycle: active
---

# Skill Builder

Show the bot a task once. It saves the steps as a skill and reruns them on a schedule.

## Workflow

1. Watch the user perform the task on the computer. Record every click, field, and file.
2. Name each step and describe what a successful result looks like.
3. Run the task once independently. Flag every place that required a guess or assumption.
4. Save the recorded steps as a skill and set a routine for it.

## Prompt template

Use this structure when starting a teaching session:

```
<job>Watch me do this task once, then turn it into a skill you can rerun.</job>
<steps>
1. Watch me do the task on your computer. Write down every click, field and file.
2. Name each step and say what the result looks like when it worked.
3. Run it once on your own. Show me every spot where you had to guess.
4. Save it as a skill and set a routine for it.
</steps>
<rules>
Use the sessions I sign you in to. Never ask for my password in chat.
If a page changes and a step breaks, stop and send me a screenshot.
Post nothing until I approve the first run.
</rules>
<routine>Mondays at 9 am</routine>
```

## Example

**Weekly sign-ups report**

- Open the admin dashboard
- Filter sign-ups to the last 7 days
- Export the table as a CSV
- Chart it next to last week
- Post the chart in #growth

Saved skill name: `weekly-signups-report`  
Runs: Monday at 9 am on its own computer.

## Rules

- Use only sessions the user has signed into. Never request a password in chat.
- If a page changes and a step fails, stop and send a screenshot.
- Do not post or send results until the user approves the first run.
