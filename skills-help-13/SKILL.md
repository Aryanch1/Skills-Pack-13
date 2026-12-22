---
name: Skills Help 13
description: "Lists all 51 commands in Skills Pack 13 (50 real work skills plus this help skill) in one place in the chat."
author: Aryanmouli Cherupalli
---

# Skills Help 13

Author: Aryanmouli Cherupalli

Theme: Help

Lists all 51 commands in Skills Pack 13 (50 real work skills plus this help skill) in one place in the chat.

## How to trigger this skill

**Command style**

- `/skills-help-13`

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skills Help 13 for this"
- "Show me all the Skills Pack 13 commands"
- "What skills are in Skills Pack 13?"

**Help style** - hear what this skill does without running it:

- `/skills-help-13 help`
- "What does /skills-help-13 do?"
- "Explain the Skills Help 13 skill"

When help is asked, describe this skill in three to five plain lines and stop. Do not run the workflow.

## What you give it

1. Nothing required. Optionally, a theme or goal, and the help skill points to the best matching commands first.

## Workflow

1. List all 51 commands grouped by theme, exactly as in the command list below.
2. If the user named a goal, highlight the three best matching commands first, then show the full list.
3. Remind the user every skill also answers to `/<command> help`.
4. Never invent commands that are not in the list below.

## Output format

Produce exactly this structure: the five theme groups with their ten commands each, then the Help entry, 51 commands total.

## Command list (51 commands)

### Agent Reliability and Human Oversight

- `/agent-run-replay-debugger-planner` - **Agent Run Replay Debugger Planner**: Plans replaying a failed agent run step by step to find where it went wrong, without repeating harmful side effects.
- `/agent-side-effect-approval-tier-planner` - **Agent Side Effect Approval Tier Planner**: Tiers agent actions by reversibility and blast radius so only risky actions wait for human approval.
- `/agent-confidence-calibration-check-planner` - **Agent Confidence Calibration Check Planner**: Checks whether an agents stated confidence matches how often it is actually right, by task type.
- `/agent-memory-poisoning-guard-planner` - **Agent Memory Poisoning Guard Planner**: Guards agent long term memory against poisoned or wrong entries being trusted forever.
- `/agent-prompt-injection-fire-drill-planner` - **Agent Prompt Injection Fire Drill Planner**: Runs a fire drill for prompt injection through documents, web pages, and tool outputs before attackers do.
- `/agent-human-review-queue-prioritizer-planner` - **Agent Human Review Queue Prioritizer Planner**: Prioritizes a human review queue for agent work by risk, value, and deadline instead of arrival order.
- `/agent-outcome-grader-rubric-builder` - **Agent Outcome Grader Rubric Builder**: Builds a grading rubric for agent outcomes that judges the result a user received, not just the steps taken.
- `/agent-failure-recovery-runbook-builder` - **Agent Failure Recovery Runbook Builder**: Writes a recovery runbook for when an agent fails mid task: partial work, user message, and safe resume.
- `/agent-multi-model-disagreement-resolver-planner` - **Agent Multi Model Disagreement Resolver Planner**: Plans what happens when two models disagree on an agent decision: tie breakers, evidence, and escalation.
- `/agent-shadow-mode-rollout-planner` - **Agent Shadow Mode Rollout Planner**: Plans a shadow mode rollout where a new agent runs silently beside the current process before it acts live.

### Creator Commerce and Digital Products

- `/creator-preorder-demand-test-planner` - **Creator Preorder Demand Test Planner**: Tests real demand with a preorder or deposit before a creator builds the full product.
- `/creator-digital-product-refund-reducer-planner` - **Creator Digital Product Refund Reducer Planner**: Reduces digital product refunds by fixing expectation gaps before and right after purchase.
- `/creator-live-bundle-drop-sequence-planner` - **Creator Live Bundle Drop Sequence Planner**: Sequences a live bundle drop: tease, demo, bundle reveal, deadline, and honest restock communication.
- `/creator-affiliate-disclosure-trust-planner` - **Creator Affiliate Disclosure Trust Planner**: Writes affiliate disclosures that keep trust: clear, early, and specific about what the creator earns.
- `/creator-subscription-perk-ladder-planner` - **Creator Subscription Perk Ladder Planner**: Designs a subscription perk ladder where each tier adds real value without starving free followers.
- `/creator-fan-poll-to-product-planner` - **Creator Fan Poll To Product Planner**: Turns fan polls into a product decision without building whatever the loudest voters demand.
- `/creator-post-purchase-upsell-sequence-planner` - **Creator Post Purchase Upsell Sequence Planner**: Plans post purchase upsells that help buyers finish what they bought instead of squeezing them.
- `/creator-seasonal-gift-guide-planner` - **Creator Seasonal Gift Guide Planner**: Builds a seasonal gift guide that earns without recommending products the creator would not gift.
- `/creator-wholesale-readiness-check-planner` - **Creator Wholesale Readiness Check Planner**: Checks whether a creator product is ready for wholesale: margins, packaging, capacity, and retailer terms.
- `/creator-return-window-communication-planner` - **Creator Return Window Communication Planner**: Writes return window communication that is generous, clear, and reduces angry chargebacks.

### Solo Founder Product and Sales Operations

- `/solo-founder-pricing-page-proof-planner` - **Solo Founder Pricing Page Proof Planner**: Adds proof to a pricing page: who it is for, outcomes, guarantees, and honest plan differences.
- `/solo-founder-customer-call-note-system-planner` - **Solo Founder Customer Call Note System Planner**: Builds a customer call note system one founder can keep up: capture, tag, and act weekly.
- `/solo-founder-feature-kill-decision-planner` - **Solo Founder Feature Kill Decision Planner**: Decides whether to kill a feature using usage, maintenance cost, and the users who would grieve it.
- `/solo-founder-integration-partner-pitch-planner` - **Solo Founder Integration Partner Pitch Planner**: Pitches an integration partner as a solo founder: mutual users, build effort, and a small first step.
- `/solo-founder-docs-to-sales-asset-planner` - **Solo Founder Docs To Sales Asset Planner**: Turns help docs into sales assets: searchable answers that prove the product works before signup.
- `/solo-founder-trial-expiry-rescue-planner` - **Solo Founder Trial Expiry Rescue Planner**: Rescues expiring trials with help based on what the user actually did, not generic discount blasts.
- `/solo-founder-bug-severity-triage-planner` - **Solo Founder Bug Severity Triage Planner**: Triages bugs by user harm for a one person team: fix now, schedule, or honestly decline.
- `/solo-founder-validation-interview-script-planner` - **Solo Founder Validation Interview Script Planner**: Writes validation interviews that test a problem without pitching the solution into false praise.
- `/solo-founder-annual-plan-discount-planner` - **Solo Founder Annual Plan Discount Planner**: Designs an annual plan discount that improves cash flow without training users to never pay monthly.
- `/solo-founder-sales-pipeline-planner` - **Solo Founder Sales Pipeline Planner**: Runs a founder led sales pipeline with stages, next steps, and a weekly review one person can sustain.

### On Device AI, Wearables and Private Assistants

- `/wearable-ai-notification-summary-planner` - **Wearable AI Notification Summary Planner**: Plans wearable AI notification summaries that respect urgency and never bury the one message that matters.
- `/on-device-document-question-planner` - **On Device Document Question Planner**: Plans asking questions over private documents entirely on device, with honest limits on document size.
- `/phone-ai-accessibility-voice-control-planner` - **Phone AI Accessibility Voice Control Planner**: Plans voice control for phone AI features for users who cannot rely on touch, with confirmation for risky actions.
- `/offline-map-ai-guide-planner` - **Offline Map AI Guide Planner**: Plans an offline AI travel guide over downloaded maps: what works without signal and what honestly does not.
- `/on-device-receipt-privacy-planner` - **On Device Receipt Privacy Planner**: Plans scanning receipts on device for expenses without sending financial details to a cloud service.
- `/local-ai-writing-tone-checker-planner` - **Local AI Writing Tone Checker Planner**: Plans a local AI tone checker for sensitive writing that never uploads drafts.
- `/on-device-child-safety-photo-filter-planner` - **On Device Child Safety Photo Filter Planner**: Plans on device photo filtering for child safety with parent review and no cloud upload of family photos.
- `/edge-ai-model-update-rollback-planner` - **Edge AI Model Update Rollback Planner**: Plans updating on device AI models with staged rollout and instant rollback when quality drops.
- `/private-ai-search-history-controls-planner` - **Private AI Search History Controls Planner**: Designs controls for AI search history: pause, auto delete, and per topic exclusion users actually find.
- `/smart-glasses-privacy-indicator-planner` - **Smart Glasses Privacy Indicator Planner**: Plans privacy indicators and consent behavior for AI smart glasses recording in public and private spaces.

### Job Hunt and Career Proof in the AI Era

- `/job-application-evidence-pack-planner` - **Job Application Evidence Pack Planner**: Assembles an evidence pack per application: matched requirements, proof links, and honest gaps.
- `/technical-interview-system-design-drill-planner` - **Technical Interview System Design Drill Planner**: Drills system design interviews with timed prompts, tradeoffs spoken aloud, and a scoring checklist.
- `/recruiter-followup-value-add-planner` - **Recruiter Followup Value Add Planner**: Writes recruiter follow ups that add new value each time instead of just checking in.
- `/remote-job-timezone-fit-checker-planner` - **Remote Job Timezone Fit Checker Planner**: Checks remote job timezone fit honestly: overlap hours, meeting load, and async expectations.
- `/career-skill-proof-sprint-planner` - **Career Skill Proof Sprint Planner**: Plans a two week sprint to prove one career skill with a public artifact, not just a course certificate.
- `/linkedin-content-for-job-search-planner` - **Linkedin Content For Job Search Planner**: Plans LinkedIn content that supports a job search: proof posts, lessons, and visibility without begging.
- `/referral-ask-timing-planner` - **Referral Ask Timing Planner**: Times and writes referral asks so contacts can say yes easily and honestly.
- `/take-home-assignment-scope-planner` - **Take Home Assignment Scope Planner**: Scopes a take home assignment to impress within the stated time box instead of gold plating for days.
- `/interview-debrief-self-review-planner` - **Interview Debrief Self Review Planner**: Reviews your own interview performance within an hour while memory is fresh, without spiraling.
- `/salary-range-research-brief-planner` - **Salary Range Research Brief Planner**: Builds a salary range brief from multiple sources with location and level adjustments shown.

### Help

- `/skills-help-13` - **Skills Help 13**: Lists all 51 commands in Skills Pack 13 in one place.

## Honesty rules

- List only the 51 real commands above; never invent extra skills.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: /skills-help-13

Output: All 51 commands listed by theme (10 per theme across five themes, plus /skills-help-13 itself), each with its one-line description, and a reminder that every skill answers to /<command> help. Count verified: 51.
