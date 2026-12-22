---
name: Offline Map AI Guide Planner
description: "Plans an offline AI travel guide over downloaded maps: what works without signal and what honestly does not."
author: Aryanmouli Cherupalli
---

# Offline Map AI Guide Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI, Wearables and Private Assistants

Plans an offline AI travel guide over downloaded maps: what works without signal and what honestly does not.

## How to trigger this skill

**Command style**

- `/offline-map-ai-guide-planner`
- `/offline-map-ai-guide-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Offline Map AI Guide Planner for this"
- "Plans an offline AI travel guide over downloaded maps: what works without signal and what honestly does not."
- "Run /offline-map-ai-guide-planner on my details"

**Help style** - hear what this skill does without running it:

- `/offline-map-ai-guide-planner help`
- "What does /offline-map-ai-guide-planner do?"
- "Explain the Offline Map AI Guide Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. region and map data size
2. guide features wanted
3. update rhythm

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Bundle maps, places, and language packs as one download.
2. Answer from downloaded data only, label stale information.
3. Queue questions needing live data for when signal returns.
4. Show download size and storage before starting.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OFFLINE MAP AI GUIDE PLANNER RESULT
Download bundle: <...>
Stale labels: <...>
Queued questions: <...>
Size honesty: <...>
```

## Honesty rules

- Offline guides that silently guess opening hours strand travelers.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Hiking region guide with trails, shelters, and water sources.

Output:

```
OFFLINE MAP AI GUIDE PLANNER RESULT
Download bundle: Download bundle: Maps, shelters, and emergency info in one 400 MB pack
Stale labels: Stale labels: Water source data dated, shown with last verified date
Queued questions: Queued questions: Weather questions queue until signal returns
Size honesty: Size honesty: Size and storage check shown before download starts
```
