---
name: Creator Fan Poll To Product Planner
description: "Turns fan polls into a product decision without building whatever the loudest voters demand."
author: Aryanmouli Cherupalli
---

# Creator Fan Poll To Product Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Digital Products

Turns fan polls into a product decision without building whatever the loudest voters demand.

## How to trigger this skill

**Command style**

- `/creator-fan-poll-to-product-planner`
- `/creator-fan-poll-to-product-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Fan Poll To Product Planner for this"
- "Turns fan polls into a product decision without building whatever the loudest voters demand."
- "Run /creator-fan-poll-to-product-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-fan-poll-to-product-planner help`
- "What does /creator-fan-poll-to-product-planner do?"
- "Explain the Creator Fan Poll To Product Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. poll questions and results
2. audience segments voting
3. product options considered

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Poll on problems and outcomes, not feature wish lists.
2. Weight votes by buyer history where data allows.
3. Validate the winner with a small paid test before building.
4. Report back what was chosen and what was not, and why.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR FAN POLL TO PRODUCT PLANNER RESULT
Poll design: <...>
Vote weighting: <...>
Validation test: <...>
Report back: <...>
```

## Honesty rules

- Poll voters are fans, not necessarily buyers; never confuse the two.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Art creator polling between a brush pack, a course, and print drops.

Output:

```
CREATOR FAN POLL TO PRODUCT PLANNER RESULT
Poll design: Poll design: Asked which outcome fans want, not which product name
Vote weighting: Vote weighting: Past buyers votes counted separately from followers
Validation test: Validation test: Winning brush pack offered as preorder first
Report back: Report back: Post explaining choice and course timeline honestly
```
