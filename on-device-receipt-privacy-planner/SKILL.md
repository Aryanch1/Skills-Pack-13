---
name: On Device Receipt Privacy Planner
description: "Plans scanning receipts on device for expenses without sending financial details to a cloud service."
author: Aryanmouli Cherupalli
---

# On Device Receipt Privacy Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI, Wearables and Private Assistants

Plans scanning receipts on device for expenses without sending financial details to a cloud service.

## How to trigger this skill

**Command style**

- `/on-device-receipt-privacy-planner`
- `/on-device-receipt-privacy-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use On Device Receipt Privacy Planner for this"
- "Plans scanning receipts on device for expenses without sending financial details to a cloud service."
- "Run /on-device-receipt-privacy-planner on my details"

**Help style** - hear what this skill does without running it:

- `/on-device-receipt-privacy-planner help`
- "What does /on-device-receipt-privacy-planner do?"
- "Explain the On Device Receipt Privacy Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. receipt types scanned
2. expense fields needed
3. sharing requirements

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract merchant, date, total, and tax locally.
2. Blur card numbers before any optional sharing.
3. Let users correct extraction before saving.
4. Export to accounting tools only by explicit action.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ON DEVICE RECEIPT PRIVACY PLANNER RESULT
Local extraction: <...>
Redaction step: <...>
Correction flow: <...>
Export rule: <...>
```

## Honesty rules

- Receipts reveal health, location, and habits; treat them as sensitive.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Freelancer scanning 40 receipts monthly for expense reports.

Output:

```
ON DEVICE RECEIPT PRIVACY PLANNER RESULT
Local extraction: Local extraction: Merchant, date, total, and tax read on phone
Redaction step: Redaction step: Card digits blurred in stored image automatically
Correction flow: Correction flow: Low confidence fields highlighted for one tap fix
Export rule: Export rule: CSV export only when user chooses accounting tool
```
