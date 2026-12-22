---
name: Agent Shadow Mode Rollout Planner
description: "Plans a shadow mode rollout where a new agent runs silently beside the current process before it acts live."
author: Aryanmouli Cherupalli
---

# Agent Shadow Mode Rollout Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Plans a shadow mode rollout where a new agent runs silently beside the current process before it acts live.

## How to trigger this skill

**Command style**

- `/agent-shadow-mode-rollout-planner`
- `/agent-shadow-mode-rollout-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Shadow Mode Rollout Planner for this"
- "Plans a shadow mode rollout where a new agent runs silently beside the current process before it acts live."
- "Run /agent-shadow-mode-rollout-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-shadow-mode-rollout-planner help`
- "What does /agent-shadow-mode-rollout-planner do?"
- "Explain the Agent Shadow Mode Rollout Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current process and its baseline results
2. new agent decisions to shadow
3. go live criteria

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Run the agent in shadow, recording decisions without acting.
2. Compare shadow decisions against human decisions daily.
3. Investigate every high stakes divergence before go live.
4. Set a dated go or no go decision with criteria written in advance.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SHADOW MODE ROLLOUT PLANNER RESULT
Shadow setup: <...>
Comparison rhythm: <...>
Divergence review: <...>
Go live criteria: <...>
```

## Honesty rules

- Shadow results flatter agents because nobody reacts to their mistakes; say so.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: New scheduling agent proposed to replace manual appointment booking.

Output:

```
AGENT SHADOW MODE ROLLOUT PLANNER RESULT
Shadow setup: Shadow setup: Agent proposes slots silently, staff book as usual for two weeks
Comparison rhythm: Comparison rhythm: Daily diff of proposed versus booked slots
Divergence review: Divergence review: Every double booking proposal investigated same day
Go live criteria: Go live criteria: Under 2 percent harmful divergence and staff sign off
```
