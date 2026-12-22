---
name: On Device Child Safety Photo Filter Planner
description: "Plans on device photo filtering for child safety with parent review and no cloud upload of family photos."
author: Aryanmouli Cherupalli
---

# On Device Child Safety Photo Filter Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI, Wearables and Private Assistants

Plans on device photo filtering for child safety with parent review and no cloud upload of family photos.

## How to trigger this skill

**Command style**

- `/on-device-child-safety-photo-filter-planner`
- `/on-device-child-safety-photo-filter-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use On Device Child Safety Photo Filter Planner for this"
- "Plans on device photo filtering for child safety with parent review and no cloud upload of family photos."
- "Run /on-device-child-safety-photo-filter-planner on my details"

**Help style** - hear what this skill does without running it:

- `/on-device-child-safety-photo-filter-planner help`
- "What does /on-device-child-safety-photo-filter-planner do?"
- "Explain the On Device Child Safety Photo Filter Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. photo sources on device
2. filtering goals
3. parent review needs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify locally and quarantine, never auto delete.
2. Parents review quarantined items with context.
3. No family photo leaves the device for classification.
4. Log filter decisions parents can audit and reverse.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ON DEVICE CHILD SAFETY PHOTO FILTER PLANNER RESULT
Local classification: <...>
Quarantine flow: <...>
Upload ban: <...>
Audit log: <...>
```

## Honesty rules

- Auto deleting family photos on a classifier guess is unacceptable.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Parent wanting shared family album screened before kids view it.

Output:

```
ON DEVICE CHILD SAFETY PHOTO FILTER PLANNER RESULT
Local classification: Local classification: Images screened on device before album display
Quarantine flow: Quarantine flow: Flagged photos held for parent review, not deleted
Upload ban: Upload ban: No photo sent to cloud for screening, stated plainly
Audit log: Audit log: Parent sees every flag with reason and undo
```
