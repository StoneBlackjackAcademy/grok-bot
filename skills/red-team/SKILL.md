---
name: red-team
description: "Hunt for the assumption that could sink a plan and design the cheapest test. Use when the user wants a Grok Bot to stress-test a plan before money is spent."
type: workflow
lifecycle: active
---

# Red Team

Hand it your plan. A second Bot hunts for the assumption that could sink it and the cheapest test.

## Workflow

1. List everything that must be true for the plan to work.
2. Rate each one for how likely it is to be wrong and how much damage that would do.
3. Imagine it is one year later and the plan failed. Write the story of how it happened.
4. For the riskiest one, design a test that takes under two weeks and costs very little.

## Prompt template

```
<job>Try to break this plan before I spend money on it: [plan].</job>
<steps>
1. List everything that must be true for the plan to work.
2. Rate each one for how likely it is to be wrong and how much damage that would do.
3. Imagine it is one year later and the plan failed. Write the story of how it happened.
4. For the riskiest one, design a test that takes under two weeks and costs very little.
</steps>
<rules>
Attack the plan, never the person. Leave out praise.
Hand your notes to my main Bot. End with the number that means stop.
</rules>
<routine>Before each big decision</routine>
```

## Example

**Plan · open a second shop**

1. Regulars will travel to the new shop
2. You can hire a manager by May
3. The rent stays the same
4. The new sign gets noticed

Test number 1 first: Run a pop-up there for two weekends. Stop the plan if fewer than 40% regulars show up.

## Rules

- Attack the plan, never the person. Leave out praise.
- Hand notes to the main Bot. End with the number that means stop.
- Connect: plan in Notion or Drive.
- Needs approval before it shares the plan.
