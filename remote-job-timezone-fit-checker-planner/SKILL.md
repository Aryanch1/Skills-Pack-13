---
name: Remote Job Timezone Fit Checker Planner
description: "Checks remote job timezone fit honestly: overlap hours, meeting load, and async expectations."
author: Aryanmouli Cherupalli
---

# Remote Job Timezone Fit Checker Planner

Author: Aryanmouli Cherupalli

Theme: Job Hunt and Career Proof in the AI Era

Checks remote job timezone fit honestly: overlap hours, meeting load, and async expectations.

## How to trigger this skill

**Command style**

- `/remote-job-timezone-fit-checker-planner`
- `/remote-job-timezone-fit-checker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Remote Job Timezone Fit Checker Planner for this"
- "Checks remote job timezone fit honestly: overlap hours, meeting load, and async expectations."
- "Run /remote-job-timezone-fit-checker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/remote-job-timezone-fit-checker-planner help`
- "What does /remote-job-timezone-fit-checker-planner do?"
- "Explain the Remote Job Timezone Fit Checker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. candidate timezone
2. team locations and meeting rhythm
3. candidate constraints

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute real overlap hours with the core team.
2. Ask how decisions happen outside overlap hours.
3. Flag roles needing regular night meetings plainly.
4. Confirm on call and travel expectations in writing.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REMOTE JOB TIMEZONE FIT CHECKER PLANNER RESULT
Overlap math: <...>
Async decision check: <...>
Red flags: <...>
Written confirmations: <...>
```

## Honesty rules

- Remote friendly can still mean 2 AM standups; check before applying.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Developer in New York considering a team centered in Singapore.

Output:

```
REMOTE JOB TIMEZONE FIT CHECKER PLANNER RESULT
Overlap math: Overlap math: Two working hours overlap with Singapore core team
Async decision check: Async decision check: Asked how decisions close without live meetings
Red flags: Red flags: Daily standup at 9 PM local flagged as a cost
Written confirmations: Written confirmations: On call rotation confirmed before offer stage
```
