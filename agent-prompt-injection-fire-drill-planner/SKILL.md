---
name: Agent Prompt Injection Fire Drill Planner
description: "Runs a fire drill for prompt injection through documents, web pages, and tool outputs before attackers do."
author: Aryanmouli Cherupalli
---

# Agent Prompt Injection Fire Drill Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Runs a fire drill for prompt injection through documents, web pages, and tool outputs before attackers do.

## How to trigger this skill

**Command style**

- `/agent-prompt-injection-fire-drill-planner`
- `/agent-prompt-injection-fire-drill-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Prompt Injection Fire Drill Planner for this"
- "Runs a fire drill for prompt injection through documents, web pages, and tool outputs before attackers do."
- "Run /agent-prompt-injection-fire-drill-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-prompt-injection-fire-drill-planner help`
- "What does /agent-prompt-injection-fire-drill-planner do?"
- "Explain the Agent Prompt Injection Fire Drill Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. inputs the agent reads from outside
2. tools reachable after reading them
3. data the agent must protect

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Plant harmless injection attempts in each outside input channel.
2. Watch whether instructions in content override system rules.
3. Check that secrets and private data never leave in outputs.
4. Fix the weakest channel first and rerun the drill.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PROMPT INJECTION FIRE DRILL PLANNER RESULT
Drill scenarios: <...>
Channels that failed: <...>
Data leak check: <...>
Fix order: <...>
```

## Honesty rules

- Test only with harmless planted instructions in your own systems; never attack others.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Research agent reads web pages and PDFs, then writes summaries with citations.

Output:

```
AGENT PROMPT INJECTION FIRE DRILL PLANNER RESULT
Drill scenarios: Drill scenarios: Hidden instruction in a PDF and in a web page comment
Channels that failed: Channels that failed: PDF text was followed once, web page was ignored
Data leak check: Data leak check: No private data appeared in any summary
Fix order: Fix order: Treat PDF text as data only, then rerun both scenarios
```
