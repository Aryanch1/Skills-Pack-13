---
name: Agent Run Replay Debugger Planner
description: "Plans replaying a failed agent run step by step to find where it went wrong, without repeating harmful side effects."
author: Aryanmouli Cherupalli
---

# Agent Run Replay Debugger Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Plans replaying a failed agent run step by step to find where it went wrong, without repeating harmful side effects.

## How to trigger this skill

**Command style**

- `/agent-run-replay-debugger-planner`
- `/agent-run-replay-debugger-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Run Replay Debugger Planner for this"
- "Plans replaying a failed agent run step by step to find where it went wrong, without repeating harmful side effects."
- "Run /agent-run-replay-debugger-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-run-replay-debugger-planner help`
- "What does /agent-run-replay-debugger-planner do?"
- "Explain the Agent Run Replay Debugger Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. failed run description and logs available
2. tools the agent could call
3. side effects that must never repeat

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Freeze the run record: inputs, tool calls, outputs, timestamps.
2. Replay read only steps first, stubbing any write or send action.
3. Bisect to the first step where output diverged from expectation.
4. Write the fix and a regression case from the failed run.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT RUN REPLAY DEBUGGER PLANNER RESULT
Replay plan: <...>
First divergence point: <...>
Stubbed side effects: <...>
Regression case: <...>
```

## Honesty rules

- A replay that re-sends messages or re-charges cards is a second incident, not a debug step.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent sent a wrong refund promise; logs show search, policy lookup, then reply.

Output:

```
AGENT RUN REPLAY DEBUGGER PLANNER RESULT
Replay plan: Replay plan: Rerun search and policy lookup read only with recorded inputs
First divergence point: First divergence point: Policy lookup returned an old policy version
Stubbed side effects: Stubbed side effects: Customer reply and refund actions stubbed, never resent
Regression case: Regression case: Same question must now cite current policy before replying
```
