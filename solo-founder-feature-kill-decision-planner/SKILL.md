---
name: Solo Founder Feature Kill Decision Planner
description: "Decides whether to kill a feature using usage, maintenance cost, and the users who would grieve it."
author: Aryanmouli Cherupalli
---

# Solo Founder Feature Kill Decision Planner

Author: Aryanmouli Cherupalli

Theme: Solo Founder Product and Sales Operations

Decides whether to kill a feature using usage, maintenance cost, and the users who would grieve it.

## How to trigger this skill

**Command style**

- `/solo-founder-feature-kill-decision-planner`
- `/solo-founder-feature-kill-decision-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Solo Founder Feature Kill Decision Planner for this"
- "Decides whether to kill a feature using usage, maintenance cost, and the users who would grieve it."
- "Run /solo-founder-feature-kill-decision-planner on my details"

**Help style** - hear what this skill does without running it:

- `/solo-founder-feature-kill-decision-planner help`
- "What does /solo-founder-feature-kill-decision-planner do?"
- "Explain the Solo Founder Feature Kill Decision Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. feature and usage data
2. maintenance burden
3. users who depend on it

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Measure real usage over 90 days, not launch week spikes.
2. Price the maintenance: bugs, support, and blocked changes.
3. Name dependent users and give them a migration path.
4. Announce with a date, a reason, and an export option.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SOLO FOUNDER FEATURE KILL DECISION PLANNER RESULT
Usage evidence: <...>
Maintenance cost: <...>
Migration path: <...>
Announcement plan: <...>
```

## Honesty rules

- Killing a feature silently breaks workflows users built on your promise.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Reporting tool feature used by 3 percent of accounts, heavy support load.

Output:

```
SOLO FOUNDER FEATURE KILL DECISION PLANNER RESULT
Usage evidence: Usage evidence: 3 percent weekly use over 90 days, falling
Maintenance cost: Maintenance cost: Two support tickets weekly and blocks export rewrite
Migration path: Migration path: CSV export plus guide for the dependent accounts
Announcement plan: Announcement plan: 60 day notice with reason and export deadline
```
