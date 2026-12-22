---
name: Wearable AI Notification Summary Planner
description: "Plans wearable AI notification summaries that respect urgency and never bury the one message that matters."
author: Aryanmouli Cherupalli
---

# Wearable AI Notification Summary Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI, Wearables and Private Assistants

Plans wearable AI notification summaries that respect urgency and never bury the one message that matters.

## How to trigger this skill

**Command style**

- `/wearable-ai-notification-summary-planner`
- `/wearable-ai-notification-summary-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Wearable AI Notification Summary Planner for this"
- "Plans wearable AI notification summaries that respect urgency and never bury the one message that matters."
- "Run /wearable-ai-notification-summary-planner on my details"

**Help style** - hear what this skill does without running it:

- `/wearable-ai-notification-summary-planner help`
- "What does /wearable-ai-notification-summary-planner do?"
- "Explain the Wearable AI Notification Summary Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. notification sources
2. urgency signals available
3. wearable display limits

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify notifications: interrupt now, summary later, silent.
2. Summarize threads, never single urgent messages.
3. Show sender and stakes in the first line of every summary.
4. Let users audit what was summarized away each evening.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEARABLE AI NOTIFICATION SUMMARY PLANNER RESULT
Urgency classes: <...>
Summary rules: <...>
First line format: <...>
Evening audit: <...>
```

## Honesty rules

- A summary that buries a family emergency under newsletters is a failure.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Smartwatch user getting 120 notifications daily across six apps.

Output:

```
WEARABLE AI NOTIFICATION SUMMARY PLANNER RESULT
Urgency classes: Urgency classes: Family and calendar interrupts, news summarized hourly
Summary rules: Summary rules: Group chats summarized, direct urgent messages shown whole
First line format: First line format: Sender plus stakes before any summary text
Evening audit: Evening audit: Daily list of summarized items with one tap expand
```
