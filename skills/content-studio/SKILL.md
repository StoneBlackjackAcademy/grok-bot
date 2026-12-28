---
name: content-studio
description: "Turn a ten-minute voice note into a week of posts that sound like the user. Use when the user wants a Grok Bot to extract content pieces from a recording in their voice."
type: workflow
lifecycle: active
---

# Content Studio

Send it a ten-minute voice note. It turns it into a week of posts that sound like you.

## Workflow

1. Read 20 posts the user wrote. List how they open, how long their sentences are and words they never use.
2. Pull the strongest stories and opinions from the voice note, with the time of each.
3. Write one long post, one short post, one newsletter, one video script and a reply bank.
4. Compare each draft with their real writing. Rewrite any line they would never say.

## Prompt template

```
<job>Turn one voice note of mine into five pieces of content for the week.</job>
<steps>
1. Read 20 posts I wrote. List how I open, how long my sentences are and words I never use.
2. Pull the strongest stories and opinions from the voice note, with the time of each.
3. Write one long post, one short post, one newsletter, one video script and a reply bank.
4. Compare each draft with my real writing. Rewrite any line I would never say.
</steps>
<rules>
Use only stories, numbers and opinions that are in the recording.
If the note has two good ideas, give me two pieces. Don't stretch it to five.
</rules>
<routine>Each time I send a voice note</routine>
```

## Example

**One voice note, five pieces**

- Long post: The client who fired us (02:10)
- Short post: Never send a price by text (04:32)
- Newsletter: Three lessons from a bad year (05:15)
- Video script: How I say no to a discount (07:48)
- Reply bank: Answers to five common questions (09:01)

## Rules

- Use only stories, numbers and opinions that are in the recording.
- If the note has two good ideas, give two pieces. Don't stretch it to five.
- Connect: Google Drive, X.
- Needs approval before it publishes anything.
