---
name: Smart Glasses Privacy Indicator Planner
description: "Plans privacy indicators and consent behavior for AI smart glasses recording in public and private spaces."
author: Aryanmouli Cherupalli
---

# Smart Glasses Privacy Indicator Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI, Wearables and Private Assistants

Plans privacy indicators and consent behavior for AI smart glasses recording in public and private spaces.

## How to trigger this skill

**Command style**

- `/smart-glasses-privacy-indicator-planner`
- `/smart-glasses-privacy-indicator-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Smart Glasses Privacy Indicator Planner for this"
- "Plans privacy indicators and consent behavior for AI smart glasses recording in public and private spaces."
- "Run /smart-glasses-privacy-indicator-planner on my details"

**Help style** - hear what this skill does without running it:

- `/smart-glasses-privacy-indicator-planner help`
- "What does /smart-glasses-privacy-indicator-planner do?"
- "Explain the Smart Glasses Privacy Indicator Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recording and sensing features
2. indicator hardware available
3. places glasses will be used

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Make recording state visible to bystanders, not just wearers.
2. Default to no recording in private spaces without explicit start.
3. Give bystanders a plain explanation of what is captured.
4. Log captures wearers can review and delete.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMART GLASSES PRIVACY INDICATOR PLANNER RESULT
Bystander indicator: <...>
Private space defaults: <...>
Explanation wording: <...>
Capture log: <...>
```

## Honesty rules

- A tiny LED nobody understands is not consent communication.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Glasses with camera, microphone, and AI scene description.

Output:

```
SMART GLASSES PRIVACY INDICATOR PLANNER RESULT
Bystander indicator: Bystander indicator: Bright ring plus spoken start notice option
Private space defaults: Private space defaults: Recording off at home locations unless started
Explanation wording: Explanation wording: Short card wearers can show curious bystanders
Capture log: Capture log: Every capture listed with time, place, delete button
```
