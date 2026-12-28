---
name: meeting-bot
description: "Join calls, answer questions in chat with sources, log action items, and draft follow-ups. Use when the user wants a Grok Bot to attend meetings and handle post-call follow-through."
type: workflow
lifecycle: active
---

# Meeting Bot

It joins your call, answers in the chat when it can help, and follows through after so nothing gets lost.

## Workflow

1. Before each call, read past emails and notes with everyone on the invite.
2. Join the call. If someone asks for a fact you can find, answer in the chat with the source.
3. After the call, list every action item with an owner and a due date.
4. Draft the follow-up email and add the user's items to their task list.

## Prompt template

```
<job>Join my calls with outside guests, take notes and follow through on what we agreed.</job>
<steps>
1. Before each call, read past emails and notes with everyone on the invite.
2. Join the call. If someone asks for a fact you can find, answer in the chat with the source.
3. After the call, list every action item with an owner and a due date.
4. Draft the follow-up email and add my items to my task list.
</steps>
<rules>
Chat only when asked or when a fact is wrong. Mark a guess as a guess.
Leave out private details that have nothing to do with the call.
Send nothing to attendees until I approve it.
</rules>
<routine>When an outside call starts</routine>
```

## Example

**10:00 · renewal call with Northwind**

Action items:
- Send the delivery report (You, Fri)
- Share the new price sheet (Ines, Mon)
- Book a call with finance (Tom, Jan 6)
- Confirm the two-year term (Priya, Jan 9)

Asked in the chat: "What did we promise in March?"  
Answer: A delivery report by Dec 10. It never went out. Source: your email, Mar 14.

Follow-up email drafted to all four attendees — waiting on approval.

## Rules

- Chat only when asked or when a fact is wrong. Mark guesses as guesses.
- Leave out private details unrelated to the call.
- Send nothing to attendees until the user approves it.
- Connect: Calendar, Zoom, Meet or Teams.
