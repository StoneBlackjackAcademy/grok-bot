---
name: research-analyst
description: "Answer hard questions by reading original sources, grading them, and showing where they disagree. Use when the user wants a Grok Bot to research thoroughly and present both sides with evidence."
type: workflow
lifecycle: active
---

# Research Analyst

Ask a hard question. It reads the sources on its own computer and shows you where they disagree.

## Workflow

1. Write down what evidence would settle the question before searching.
2. Find at least eight sources. Open the original study or document, never a summary.
3. Grade each source on method, size, date and who paid for it.
4. Write the strongest case for each side in three sentences. Say how sure you are, 0 to 100.

## Prompt template

```
<job>Answer this question well enough for me to act on it: [question].</job>
<steps>
1. Write down what evidence would settle the question before you search.
2. Find at least eight sources. Open the original study or document, never a summary.
3. Grade each source on method, size, date and who paid for it.
4. Write the strongest case for each side in three sentences. Say how sure you are, 0 to 100.
</steps>
<rules>
Link every claim. If two sources copy the same study, count them as one.
Say "I could not find this" when that is true.
</rules>
<routine>When I ask a question</routine>
```

## Example

**Should we move support to chat only?**

What the sources say:
- Supports: 4
- Mixed: 3
- Against: 2

Short answer: Yes for simple questions. Keep the phone for billing problems.

Strongest case against: Customers who call may be the ones who spend the most.

How sure: ~70

What would change it: A two-week trial with your own customers.

## Rules

- Link every claim. If two sources copy the same study, count them as one.
- Say "I could not find this" when that is true.
- Connect: its browser, your Drive.
- Needs approval before it pays for a source.
