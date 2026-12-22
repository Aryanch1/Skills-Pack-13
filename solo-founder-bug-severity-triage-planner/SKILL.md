---
name: Solo Founder Bug Severity Triage Planner
description: "Triages bugs by user harm for a one person team: fix now, schedule, or honestly decline."
author: Aryanmouli Cherupalli
---

# Solo Founder Bug Severity Triage Planner

Author: Aryanmouli Cherupalli

Theme: Solo Founder Product and Sales Operations

Triages bugs by user harm for a one person team: fix now, schedule, or honestly decline.

## How to trigger this skill

**Command style**

- `/solo-founder-bug-severity-triage-planner`
- `/solo-founder-bug-severity-triage-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Solo Founder Bug Severity Triage Planner for this"
- "Triages bugs by user harm for a one person team: fix now, schedule, or honestly decline."
- "Run /solo-founder-bug-severity-triage-planner on my details"

**Help style** - hear what this skill does without running it:

- `/solo-founder-bug-severity-triage-planner help`
- "What does /solo-founder-bug-severity-triage-planner do?"
- "Explain the Solo Founder Bug Severity Triage Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. bug reports incoming
2. users affected per bug
3. release rhythm

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score harm: data loss, blocked work, annoyance, cosmetic.
2. Fix data loss and blocked work before any feature work.
3. Batch cosmetic fixes into one weekly release.
4. Reply to every reporter with the decision and timing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SOLO FOUNDER BUG SEVERITY TRIAGE PLANNER RESULT
Severity tiers: <...>
Fix order: <...>
Batching rhythm: <...>
Reporter replies: <...>
```

## Honesty rules

- Calling every bug critical means nothing is; tiers must force choices.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Solo founder with 25 open bug reports and weekly releases.

Output:

```
SOLO FOUNDER BUG SEVERITY TRIAGE PLANNER RESULT
Severity tiers: Severity tiers: One data loss, four blocked, rest annoyance or cosmetic
Fix order: Fix order: Data loss today, blocked this week, cosmetic batched
Batching rhythm: Batching rhythm: Cosmetic fixes ship in Friday release
Reporter replies: Reporter replies: Each reporter gets tier and expected timing
```
