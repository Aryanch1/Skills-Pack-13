---
name: Agent Failure Recovery Runbook Builder
description: "Writes a recovery runbook for when an agent fails mid task: partial work, user message, and safe resume."
author: Aryanmouli Cherupalli
---

# Agent Failure Recovery Runbook Builder

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Writes a recovery runbook for when an agent fails mid task: partial work, user message, and safe resume.

## How to trigger this skill

**Command style**

- `/agent-failure-recovery-runbook-builder`
- `/agent-failure-recovery-runbook-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Failure Recovery Runbook Builder for this"
- "Writes a recovery runbook for when an agent fails mid task: partial work, user message, and safe resume."
- "Run /agent-failure-recovery-runbook-builder on my details"

**Help style** - hear what this skill does without running it:

- `/agent-failure-recovery-runbook-builder help`
- "What does /agent-failure-recovery-runbook-builder do?"
- "Explain the Agent Failure Recovery Runbook Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. multi step task the agent performs
2. points where it can fail
3. what partial work looks like

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map failure points and the state left behind at each.
2. Define resume rules: retry, restart, or hand to human.
3. Write the honest user message for each failure point.
4. Drill one failure monthly so the runbook stays real.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT FAILURE RECOVERY RUNBOOK BUILDER RESULT
Failure map: <...>
Resume rules: <...>
User messages: <...>
Drill schedule: <...>
```

## Honesty rules

- Never tell users nothing happened when partial work already changed their data.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent migrates a mailing list between tools in five steps.

Output:

```
AGENT FAILURE RECOVERY RUNBOOK BUILDER RESULT
Failure map: Failure map: Failure after import leaves duplicate contacts flagged
Resume rules: Resume rules: Resume from step three with deduplication, never restart blind
User messages: User messages: Plain note naming what moved and what is paused
Drill schedule: Drill schedule: One simulated mid migration failure each month
```
