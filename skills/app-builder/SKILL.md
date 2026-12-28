---
name: app-builder
description: "Build a tool from a description, write checks that prove it works, and keep fixing until every check passes. Use when the user wants a Grok Bot to create a small app or tool end-to-end."
type: workflow
lifecycle: active
---

# App Builder

Describe a tool you need. It builds it in its own terminal and keeps fixing it until every check passes.

## Workflow

1. Ask up to five questions. Then write 5 to 10 checks that prove the tool works.
2. Show the checks and wait for yes before building.
3. Build the smallest version that could pass them, and push it to a new GitHub repo.
4. Run it like a real user. Fix what fails and test everything again.

## Prompt template

```
<job>Build this tool and keep working until it passes every check: [tool].</job>
<steps>
1. Ask me up to five questions. Then write 5 to 10 checks that prove the tool works.
2. Show me the checks and wait for my yes before you build.
3. Build the smallest version that could pass them, and push it to a new GitHub repo.
4. Run it like a real user. Fix what fails and test everything again.
</steps>
<rules>
Never change a check to make it pass. Use fake data while you test.
If the same check fails three times, stop and tell me what you tried.
Ask before you add a paid service, delete a file or put it online.
</rules>
```

## Example

**Booking page · test results**

| Check                              | Try 1 | Try 2 | Try 3 |
|------------------------------------|-------|-------|-------|
| A customer can book a free time    | Pass  | Pass  | Pass  |
| Two people can't book the same time| Fail  | Fail  | Pass  |
| It works on a small phone          | Fail  | Pass  | Pass  |
| A wrong email shows a clear message| Fail  | Fail  | Pass  |
| Ready to go online                 | No    | No    | Yes   |

## Rules

- Never change a check to make it pass. Use fake data while testing.
- If the same check fails three times, stop and report what was tried.
- Ask before adding a paid service, deleting a file, or putting it online.
- Connect: its terminal, GitHub.
- Needs approval before it goes online.
