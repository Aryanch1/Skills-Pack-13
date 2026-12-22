---
name: Creator Wholesale Readiness Check Planner
description: "Checks whether a creator product is ready for wholesale: margins, packaging, capacity, and retailer terms."
author: Aryanmouli Cherupalli
---

# Creator Wholesale Readiness Check Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Digital Products

Checks whether a creator product is ready for wholesale: margins, packaging, capacity, and retailer terms.

## How to trigger this skill

**Command style**

- `/creator-wholesale-readiness-check-planner`
- `/creator-wholesale-readiness-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Wholesale Readiness Check Planner for this"
- "Checks whether a creator product is ready for wholesale: margins, packaging, capacity, and retailer terms."
- "Run /creator-wholesale-readiness-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-wholesale-readiness-check-planner help`
- "What does /creator-wholesale-readiness-check-planner do?"
- "Explain the Creator Wholesale Readiness Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product and current price
2. production capacity
3. retailers interested

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute wholesale margin after retailer cut and shipping.
2. Test packaging for shelf and shipping damage.
3. Confirm capacity for a retailer sized order without starving direct sales.
4. Write terms: minimums, payment timing, returns, exclusivity.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR WHOLESALE READINESS CHECK PLANNER RESULT
Margin math: <...>
Packaging readiness: <...>
Capacity check: <...>
Terms sheet: <...>
```

## Honesty rules

- A wholesale order that loses money per unit is a bigger loss, not growth.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Candle creator selling direct at 24 dollars, a boutique wants 200 units.

Output:

```
CREATOR WHOLESALE READINESS CHECK PLANNER RESULT
Margin math: Margin math: At 50 percent retailer cut, margin stays positive after shipping
Packaging readiness: Packaging readiness: Box survives drop test, label carries required warnings
Capacity check: Capacity check: 200 units in three weeks without pausing direct sales
Terms sheet: Terms sheet: Net 30 payment, 48 unit minimum, no exclusivity
```
