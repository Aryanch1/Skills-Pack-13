---
name: Agent Confidence Calibration Check Planner
description: "Checks whether an agents stated confidence matches how often it is actually right, by task type."
author: Aryanmouli Cherupalli
---

# Agent Confidence Calibration Check Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Checks whether an agents stated confidence matches how often it is actually right, by task type.

## How to trigger this skill

**Command style**

- `/agent-confidence-calibration-check-planner`
- `/agent-confidence-calibration-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Confidence Calibration Check Planner for this"
- "Checks whether an agents stated confidence matches how often it is actually right, by task type."
- "Run /agent-confidence-calibration-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-confidence-calibration-check-planner help`
- "What does /agent-confidence-calibration-check-planner do?"
- "Explain the Agent Confidence Calibration Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks with confidence scores
2. known correct and wrong outcomes
3. confidence bands used

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group past outcomes by stated confidence band.
2. Compare claimed confidence against actual accuracy per band.
3. Find task types where the agent is overconfident.
4. Set new thresholds for auto action versus human review.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT CONFIDENCE CALIBRATION CHECK PLANNER RESULT
Calibration table: <...>
Overconfident task types: <...>
New thresholds: <...>
Sample honesty: <...>
```

## Honesty rules

- Confidence from a small sample is a guess; state sample size beside every rate.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Classifier labels tickets with 90 percent confidence; 200 labeled outcomes exist.

Output:

```
AGENT CONFIDENCE CALIBRATION CHECK PLANNER RESULT
Calibration table: Calibration table: 90 percent band was right 74 percent of 200 cases
Overconfident task types: Overconfident task types: Billing disputes are the worst calibrated
New thresholds: New thresholds: Billing auto action only above a recalibrated 95 percent
Sample honesty: Sample honesty: Bands under 30 cases marked too small to trust
```
