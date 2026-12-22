---
name: Salary Range Research Brief Planner
description: "Builds a salary range brief from multiple sources with location and level adjustments shown."
author: Aryanmouli Cherupalli
---

# Salary Range Research Brief Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt and Career Proof in the AI Era

Builds a salary range brief from multiple sources with location and level adjustments shown.

## How to trigger this skill

**Command style**

- `/salary-range-research-brief-planner`
- `/salary-range-research-brief-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Salary Range Research Brief Planner for this"
- "Builds a salary range brief from multiple sources with location and level adjustments shown."
- "Run /salary-range-research-brief-planner on my details"

**Help style** - hear what this skill does without running it:

- `/salary-range-research-brief-planner help`
- "What does /salary-range-research-brief-planner do?"
- "Explain the Salary Range Research Brief Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. role, level, and location
2. salary sources available
3. candidate experience

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Gather ranges from at least three independent sources.
2. Adjust for location, level, and company stage explicitly.
3. Separate base, bonus, and equity; never blend them.
4. Set a walk away number before negotiation starts.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SALARY RANGE RESEARCH BRIEF PLANNER RESULT
Source ranges: <...>
Adjustments: <...>
Compensation split: <...>
Walk away number: <...>
```

## Honesty rules

- One website number is an anecdote; blended total comp hides a low base.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Mid level backend role, remote, US based candidate.

Output:

```
SALARY RANGE RESEARCH BRIEF PLANNER RESULT
Source ranges: Source ranges: Three sources gathered, ranges compared side by side
Adjustments: Adjustments: Remote and mid level adjustments shown per source
Compensation split: Compensation split: Base, bonus, and equity listed separately
Walk away number: Walk away number: Minimum base set privately before any call
```
