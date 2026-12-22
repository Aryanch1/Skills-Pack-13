---
name: On Device Document Question Planner
description: "Plans asking questions over private documents entirely on device, with honest limits on document size."
author: Aryanmouli Cherupalli
---

# On Device Document Question Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI, Wearables and Private Assistants

Plans asking questions over private documents entirely on device, with honest limits on document size.

## How to trigger this skill

**Command style**

- `/on-device-document-question-planner`
- `/on-device-document-question-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use On Device Document Question Planner for this"
- "Plans asking questions over private documents entirely on device, with honest limits on document size."
- "Run /on-device-document-question-planner on my details"

**Help style** - hear what this skill does without running it:

- `/on-device-document-question-planner help`
- "What does /on-device-document-question-planner do?"
- "Explain the On Device Document Question Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. document types and sizes
2. device capability
3. questions users ask

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Index documents locally, state what never leaves the device.
2. Show the exact passage behind every answer.
3. Declare size and format limits before users upload.
4. Offer encrypted export only by explicit user action.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ON DEVICE DOCUMENT QUESTION PLANNER RESULT
Local index plan: <...>
Citation display: <...>
Limits declaration: <...>
Export rule: <...>
```

## Honesty rules

- On device claims must name any cloud fallback, however rare.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Lawyer wanting to question client PDFs on a tablet offline.

Output:

```
ON DEVICE DOCUMENT QUESTION PLANNER RESULT
Local index plan: Local index plan: PDFs indexed on tablet, no cloud sync by default
Citation display: Citation display: Answer highlights the source passage in the PDF
Limits declaration: Limits declaration: 200 pages per document stated before import
Export rule: Export rule: Encrypted export only when user taps export
```
