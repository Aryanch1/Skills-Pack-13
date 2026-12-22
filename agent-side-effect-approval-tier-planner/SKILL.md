---
name: Agent Side Effect Approval Tier Planner
description: "Tiers agent actions by reversibility and blast radius so only risky actions wait for human approval."
author: Aryanmouli Cherupalli
---

# Agent Side Effect Approval Tier Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Tiers agent actions by reversibility and blast radius so only risky actions wait for human approval.

## How to trigger this skill

**Command style**

- `/agent-side-effect-approval-tier-planner`
- `/agent-side-effect-approval-tier-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Side Effect Approval Tier Planner for this"
- "Tiers agent actions by reversibility and blast radius so only risky actions wait for human approval."
- "Run /agent-side-effect-approval-tier-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-side-effect-approval-tier-planner help`
- "What does /agent-side-effect-approval-tier-planner do?"
- "Explain the Agent Side Effect Approval Tier Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. actions the agent can take
2. which actions are reversible
3. cost of a wrong action

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every action with reversibility and who is affected.
2. Tier actions: auto, notify after, approve before, never.
3. Set approval expiry so stale approvals cannot execute late.
4. Review tiers after the first month of real incidents.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SIDE EFFECT APPROVAL TIER PLANNER RESULT
Action tiers: <...>
Approval triggers: <...>
Expiry rules: <...>
Review rhythm: <...>
```

## Honesty rules

- Approval for everything trains humans to click yes without reading; tier honestly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Inbox agent can draft, send, archive, delete, and book meetings.

Output:

```
AGENT SIDE EFFECT APPROVAL TIER PLANNER RESULT
Action tiers: Action tiers: Draft and archive auto, send notify after, delete approve before
Approval triggers: Approval triggers: Any delete and any meeting over four people
Expiry rules: Expiry rules: Approvals expire after four hours and must be re-requested
Review rhythm: Review rhythm: Monthly check of approved actions that were still wrong
```
