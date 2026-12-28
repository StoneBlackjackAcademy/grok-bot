---
name: brand-listener
description: "Search X, Reddit, Hacker News and news for brand mentions, filter noise, group what people say, and flag posts worth a reply. Use when the user wants a Grok Bot to monitor and summarize relevant brand mentions."
type: workflow
lifecycle: active
---

# Brand Listener

It reads X, Reddit and Hacker News for your name and sends you only the mentions that matter.

## Workflow

1. Search X, Reddit, Hacker News and news sites for the brand and product names.
2. Drop spam, reposts and anything older than the last run.
3. Group the rest by what people praise, ask for or complain about. Count each group.
4. Flag up to three posts worth a reply and draft one in the user's voice for each.

## Prompt template

```
<job>Find what people say about [brand] and send me the mentions that matter.</job>
<steps>
1. Search X, Reddit, Hacker News and news sites for my brand and product names.
2. Drop spam, reposts and anything older than your last run.
3. Group the rest by what people praise, ask for or complain about. Count each group.
4. Flag up to three posts worth a reply and draft one in my voice for each.
</steps>
<rules>
Quote people word for word and link every post. Never reply or like anything yourself.
If a day has nothing worth reading, skip the digest.
</rules>
<routine>Weekdays at 9 am</routine>
```

## Example

**Friday 9:00 · weekday digest**

Mentions that cleared the bar:
- X: 14
- Reddit: 9
- Hacker News: 4
- News: 1

31 more dropped as spam, reposts or old.

Said most: "Setup took 2 minutes."

Worth a reply: A Reddit thread asking for an alternative to you. Reply drafted.

Words for your site: "It keeps working while I sleep."

## Rules

- Quote people word for word and link every post.
- Never reply or like anything yourself.
- If a day has nothing worth reading, skip the digest.
- Connect: X, web search.
- Needs approval before it replies to anyone.
