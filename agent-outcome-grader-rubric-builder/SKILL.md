---
name: Agent Outcome Grader Rubric Builder
description: "Builds a grading rubric for agent outcomes that judges the result a user received, not just the steps taken."
author: Aryanmouli Cherupalli
---

# Agent Outcome Grader Rubric Builder

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Builds a grading rubric for agent outcomes that judges the result a user received, not just the steps taken.

## How to trigger this skill

**Command style**

- `/agent-outcome-grader-rubric-builder`
- `/agent-outcome-grader-rubric-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Outcome Grader Rubric Builder for this"
- "Builds a grading rubric for agent outcomes that judges the result a user received, not just the steps taken."
- "Run /agent-outcome-grader-rubric-builder on my details"

**Help style** - hear what this skill does without running it:

- `/agent-outcome-grader-rubric-builder help`
- "What does /agent-outcome-grader-rubric-builder do?"
- "Explain the Agent Outcome Grader Rubric Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent task and user promise
2. examples of good and bad outcomes
3. who grades and how often

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define outcome dimensions: correctness, completeness, tone, timeliness.
2. Write anchored examples for each score level.
3. Separate fatal failures from minor quality deductions.
4. Calibrate two graders on the same sample before trusting scores.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT OUTCOME GRADER RUBRIC BUILDER RESULT
Rubric dimensions: <...>
Anchored examples: <...>
Fatal failures: <...>
Calibration plan: <...>
```

## Honesty rules

- A fluent wrong answer scores zero on correctness however polished it sounds.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent books travel and sends itineraries to clients.

Output:

```
AGENT OUTCOME GRADER RUBRIC BUILDER RESULT
Rubric dimensions: Rubric dimensions: Correct dates, correct traveler, price honored, clear itinerary
Anchored examples: Anchored examples: Wrong date example scores zero, typo example loses one point
Fatal failures: Fatal failures: Wrong traveler or wrong date fails the whole outcome
Calibration plan: Calibration plan: Two graders score 20 past bookings, reconcile gaps
```
