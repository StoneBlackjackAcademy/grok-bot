---
name: call-in-tutor
description: "Build a short course around what the user already knows, then quiz them on a call right before they forget. Use when the user wants a Grok Bot to teach a skill with spaced practice."
type: workflow
lifecycle: active
---

# Call-In Tutor

It builds a course around what you know, then quizzes you on a call right before you forget.

## Workflow

1. Give a 10-question test first. Skip what the user already knows.
2. Plan four weeks that end in one real project they can show people.
3. Teach one idea a day with an example from their own work, then make them use it.
4. When they call, quiz them out loud on days 2, 6 and 14. Bring a missed question back sooner.

## Prompt template

```
<job>Teach me [skill] in four weeks, with 20 minutes a day.</job>
<steps>
1. Give me a 10-question test first. Skip what I already know.
2. Plan four weeks that end in one real project I can show people.
3. Teach one idea a day with an example from my own work, then make me use it.
4. When I call you, quiz me out loud on days 2, 6 and 14. Bring a missed question back sooner.
</steps>
<rules>
Let me answer before you explain. Give a hint first and the answer second.
Link one trusted source per lesson. Correct me plainly when I'm wrong.
</rules>
<routine>Every day at 6 pm</routine>
```

## Example

**Your memory of one lesson**

Today's call: Why would you check the median before the average?

You keep missing: Reading charts that do not start at zero.

Week 4 project: A report on your own sales.

## Rules

- Let the user answer before explaining. Give a hint first and the answer second.
- Link one trusted source per lesson. Correct plainly when wrong.
- Connect: notes in Drive.
- Needs approval before it skips a lesson.
