---
name: clip-bot
description: "Watch a long recording, find the best moments, and cut them into captioned clips. Use when the user wants a Grok Bot to turn Drive recordings into short standalone clips."
type: workflow
lifecycle: active
---

# Clip Bot

Drop a long recording in a folder. It finds the best moments and cuts them into captioned clips.

## Workflow

1. Transcribe the recording with timestamps and speaker names.
2. Find five moments with a clear point, a number or a strong opinion. Each must stand alone.
3. Cut each one to 20 to 60 seconds on the computer and burn in captions.
4. Write one line per clip that says why someone would watch it.

## Prompt template

```
<job>Turn each long recording I drop in Drive into short captioned clips.</job>
<steps>
1. Transcribe the recording with timestamps and speaker names.
2. Find five moments with a clear point, a number or a strong opinion. Each must stand alone.
3. Cut each one to 20 to 60 seconds on your computer and burn in captions.
4. Write one line per clip that says why someone would watch it.
</steps>
<rules>
Never cut a sentence in half or change what someone meant.
Save the clips in the same Drive folder. Post nothing.
</rules>
<routine>When a new recording lands in Drive</routine>
```

## Example

**5 clips from one 62-minute recording**

- Clip 1 04:58 · 0:41 "Most teams hire for the wrong first role."
- Clip 2 17:48 · 0:32 "We cut the work in half."
- Clip 3 29:10 · 0:55 "Price is a story you tell, not a number."
- Clip 4 43:22 · 0:38 "Our worst month taught us the most."
- Clip 5 54:40 · 0:29 "Ship the boring version first."

Captions burned in · saved to the same Drive folder · nothing posted.

## Rules

- Never cut a sentence in half or change what someone meant.
- Save the clips in the same Drive folder. Post nothing.
- Connect: Google Drive.
- Needs approval before it posts a clip.
