---
name: fundraising-email
description: When the user wants to write an email to an investor — cold outreach, warm intro request, follow-up after a meeting, monthly investor update, or thank-you note.
agent: content
tools: [write_to_file, search_web, view_file]
related: [pitch-deck, investor-research]
reads: [startup-context]
outputs: [deliverables/fundraising/fundraising-emails.md]
parallelizable: true
---

# Fundraising Email

## When to Use
- Cold outreach email to an investor
- Warm intro request (a "forwardable email")
- Follow-up after an investor meeting
- Monthly investor update
- Thank-you or round-closing notification

## Context Required
From `startup-context`: company one-liner, stage, key traction metrics, fundraising status, social proof.
From the user: email type, recipient (investor name and firm), prior relationship context, desired outcome.

## Workflow
1. **Read startup context** — Pull narrative, metrics, and fundraising details.
2. **Research the investor** — Use `search_web` to find the investor's recent blog posts, tweets, portfolio, and stated thesis for personalization.
3. **Determine email type** — Classify as one of the five types below.
4. **Draft the email** — Follow the type-specific template.
5. **Add personalization** — Include at least one specific reference to why this investor is a fit.
6. **Review against principles** — Check the draft against the quality checklist. Trim aggressively.
7. **Deliver** — Save to `deliverables/fundraising/`.

## Antigravity Execution
### Investor Personalization Research
```
search_web("[investor name] [firm name] blog posts thesis investments 2025")
search_web("[investor name] Twitter LinkedIn recent posts")
```
Use findings to personalize the opening line.

## The Five Email Types

### 1. Cold Outreach
**Goal**: Get a 30-minute meeting. **Length**: 5-7 sentences, under 150 words.
- Line 1: Why *this* investor specifically (1 sentence).
- Lines 2-3: What you do and for whom.
- Lines 4-5: Strongest traction proof point.
- Line 6: Specific, low-commitment ask.
- **Subject line formula**: `[Specific hook] — [Company Name]`

### 2. Warm Intro Request (The Forwardable Email)
Two parts: Note to connector (2-3 sentences) + Forwardable blurb (4-6 sentences). If the connector has to rewrite it, they won't send it.

### 3. Follow-Up After Meeting
4-8 sentences. Thank them, reference one specific thing discussed, attach requested materials, propose specific next step. **Send within 3 hours.**

### 4. Monthly Investor Update
300-500 words. Highlights (top 3 wins), KPIs table, Challenges (1-2 honest struggles), Asks (1-3 concrete requests), What's Next. Send on the same day each month.

### 5. Thank-You / Round Closing Note
3-5 sentences. If passed: thank them, leave door open, ask if they want monthly updates. Never burn bridges.

## Core Principles
1. **Brevity wins** — Over 200 words in a cold email gets skimmed.
2. **Specificity beats superlatives** — "$42K MRR growing 25% MoM" beats "fast-growing revenue".
3. **Social proof early** — Recognizable customer, investor, or accelerator in the first two lines.
4. **One clear CTA** — Every email gets exactly one ask.
5. **Personalization is mandatory** — Doubles response rates.
6. **Send Tuesday-Thursday, 8-10am investor's timezone.**

## Multi-Agent Handoff
- **Before this skill**: `investor-research` (research agent) provides the investor list and personalization data
- **After this skill**: `pitch-deck` (content agent) is attached to the email when sent

## Related Skills
- `pitch-deck` — the email drives the meeting; the deck carries the meeting
- `investor-research` — research determines who to email and what personalization to use
