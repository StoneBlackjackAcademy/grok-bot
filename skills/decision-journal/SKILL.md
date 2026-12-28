---
name: decision-journal
description: "Log decisions with voice notes, record confidence, and review after 90 days to show where judgment is off. Use when the user wants a Grok Bot to track decisions and surface calibration patterns."
type: workflow
lifecycle: active
---

# Decision Journal

Log a decision with a voice note. In 90 days it comes back and shows you where your judgment is off.

## Workflow

1. When the user sends a voice note that starts with "log", write down the choice, the options and why.
2. Ask what they expect to happen, by when, and how sure they are as a percentage.
3. Come back after 90 days and ask what really happened.
4. Every quarter, compare how sure they were with how often they were right. Turn one pattern into a rule.

## Prompt template

```
<job>Keep a journal of my big decisions and show me where my judgment is off.</job>
<steps>
1. When I send a voice note that starts with "log", write down the choice, the options and why.
2. Ask what I expect to happen, by when, and how sure I am as a percentage.
3. Come back after 90 days and ask what really happened.
4. Every quarter, compare how sure I was with how often I was right. Turn one pattern into a rule.
</steps>
<rules>
Never edit an old entry. Judge the decision and the luck separately.
Wait for 10 finished entries before you call anything a pattern.
</rules>
<routine>When I log, then every 90 days</routine>
```

## Example

**How sure you were vs how often you were right**

Your pattern: When you say 80% sure, you are right 58% of the time.

Where it happens: Hiring, and how long work takes.

Rule for next time: Add 50% to every deadline.

From 24 voice-note entries since March.

## Rules

- Never edit an old entry. Judge the decision and the luck separately.
- Wait for 10 finished entries before calling anything a pattern.
- Connect: Voice notes, Notion.
- Needs approval before it shares an entry.
