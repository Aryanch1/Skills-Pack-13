---
name: Agent Memory Poisoning Guard Planner
description: "Guards agent long term memory against poisoned or wrong entries being trusted forever."
author: Aryanmouli Cherupalli
---

# Agent Memory Poisoning Guard Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Guards agent long term memory against poisoned or wrong entries being trusted forever.

## How to trigger this skill

**Command style**

- `/agent-memory-poisoning-guard-planner`
- `/agent-memory-poisoning-guard-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Poisoning Guard Planner for this"
- "Guards agent long term memory against poisoned or wrong entries being trusted forever."
- "Run /agent-memory-poisoning-guard-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-poisoning-guard-planner help`
- "What does /agent-memory-poisoning-guard-planner do?"
- "Explain the Agent Memory Poisoning Guard Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the agent stores in memory
2. who or what can write memory
3. how memory is recalled

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Separate facts by source trust: user stated, tool verified, model inferred.
2. Quarantine inferred facts until confirmed or corroborated.
3. Add expiry and contradiction checks when new facts clash with old.
4. Plan a user visible memory review and delete path.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY POISONING GUARD PLANNER RESULT
Trust tiers: <...>
Quarantine rules: <...>
Contradiction handling: <...>
User review path: <...>
```

## Honesty rules

- An inferred fact repeated back confidently is still inferred; never promote it silently.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shopping agent remembers sizes, addresses, and preferences from chats and orders.

Output:

```
AGENT MEMORY POISONING GUARD PLANNER RESULT
Trust tiers: Trust tiers: Order verified sizes highest, chat inferred preferences lowest
Quarantine rules: Quarantine rules: Inferred address changes wait for user confirmation
Contradiction handling: Contradiction handling: New size conflicts flag both values, ask once
User review path: User review path: Monthly memory list with one tap delete per entry
```
