---
name: Agent Human Review Queue Prioritizer Planner
description: "Prioritizes a human review queue for agent work by risk, value, and deadline instead of arrival order."
author: Aryanmouli Cherupalli
---

# Agent Human Review Queue Prioritizer Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Prioritizes a human review queue for agent work by risk, value, and deadline instead of arrival order.

## How to trigger this skill

**Command style**

- `/agent-human-review-queue-prioritizer-planner`
- `/agent-human-review-queue-prioritizer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Human Review Queue Prioritizer Planner for this"
- "Prioritizes a human review queue for agent work by risk, value, and deadline instead of arrival order."
- "Run /agent-human-review-queue-prioritizer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-human-review-queue-prioritizer-planner help`
- "What does /agent-human-review-queue-prioritizer-planner do?"
- "Explain the Agent Human Review Queue Prioritizer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. items waiting for review
2. risk and value of each item
3. reviewer time available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score items by harm if wrong, value if right, and deadline.
2. Batch similar low risk items for fast approval.
3. Escalate items aging past their deadline automatically.
4. Track reviewer overrides to retrain the scoring.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT HUMAN REVIEW QUEUE PRIORITIZER PLANNER RESULT
Priority order: <...>
Batching plan: <...>
Aging escalations: <...>
Override learning: <...>
```

## Honesty rules

- First in first out is not fairness when one item can harm a customer today.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 60 agent drafted replies waiting, two involve refunds, five are time sensitive.

Output:

```
AGENT HUMAN REVIEW QUEUE PRIORITIZER PLANNER RESULT
Priority order: Priority order: Refund replies first, then time sensitive, then routine
Batching plan: Batching plan: 40 routine replies grouped by template for one pass
Aging escalations: Aging escalations: Items over four hours old ping the backup reviewer
Override learning: Override learning: Edited drafts logged weekly to improve scoring
```
