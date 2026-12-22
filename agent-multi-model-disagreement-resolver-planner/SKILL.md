---
name: Agent Multi Model Disagreement Resolver Planner
description: "Plans what happens when two models disagree on an agent decision: tie breakers, evidence, and escalation."
author: Aryanmouli Cherupalli
---

# Agent Multi Model Disagreement Resolver Planner

Author: Aryanmouli Cherupalli

Theme: Agent Reliability and Human Oversight

Plans what happens when two models disagree on an agent decision: tie breakers, evidence, and escalation.

## How to trigger this skill

**Command style**

- `/agent-multi-model-disagreement-resolver-planner`
- `/agent-multi-model-disagreement-resolver-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Multi Model Disagreement Resolver Planner for this"
- "Plans what happens when two models disagree on an agent decision: tie breakers, evidence, and escalation."
- "Run /agent-multi-model-disagreement-resolver-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-multi-model-disagreement-resolver-planner help`
- "What does /agent-multi-model-disagreement-resolver-planner do?"
- "Explain the Agent Multi Model Disagreement Resolver Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. decision both models make
2. cost of each kind of error
3. evidence available to settle disputes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify disagreements by stakes before choosing a resolver.
2. Use evidence checks for factual disputes, human review for value calls.
3. Log disagreement rate as a health signal per task type.
4. Never average two answers into a third nobody endorsed.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MULTI MODEL DISAGREEMENT RESOLVER PLANNER RESULT
Disagreement classes: <...>
Resolver per class: <...>
Logging plan: <...>
Escalation triggers: <...>
```

## Honesty rules

- Two models agreeing can still both be wrong; agreement is not proof.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two models triage support tickets into urgent or routine.

Output:

```
AGENT MULTI MODEL DISAGREEMENT RESOLVER PLANNER RESULT
Disagreement classes: Disagreement classes: Urgency disputes high stakes, category disputes low
Resolver per class: Resolver per class: Urgency goes to human, category uses keyword evidence
Logging plan: Logging plan: Disagreement rate tracked weekly by ticket type
Escalation triggers: Escalation triggers: Disagreement above 15 percent pauses auto triage
```
