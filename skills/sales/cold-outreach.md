---
name: cold-outreach
description: When a founder needs to write cold emails or LinkedIn messages to prospects, partners, or investors. Activate when the user mentions cold email, outbound, prospecting, LinkedIn outreach.
agent: content
tools: [search_web, write_to_file, browser_subagent]
related: [lead-scoring, sales-script]
reads: [startup-context]
outputs: [deliverables/sales/cold-outreach-sequence.md]
parallelizable: true
---

# Cold Outreach

## When to Use
Activate when a founder needs cold emails or LinkedIn messages to prospects, customers, investors, or strategic contacts.

## Context Required
Target prospect (name, role, company), research signals, sender positioning, platform (email/LinkedIn), batch size.

## Workflow
1. **Gather context** — Read startup-context. Ask for missing info on prospect and value prop.
2. **Research the prospect** — Use `search_web` for recent signals. Rank by tier: Tier 1 (recent news), Tier 2 (LinkedIn activity), Tier 3 (company growth signals), Tier 4 (role/industry only).
3. **Assign personalization tier** — Tier 1 (custom), Tier 2 (templated + personalized), Tier 3 (volume template).
4. **Select mode** — Quick (single connection + follow-up), Standard (four-touch sequence), Deep (multi-prospect A/B).
5. **Draft the sequence** — Follow the structure and rules below.
6. **Self-critique pass** — If you remove the personalized opening and the message still makes sense, the personalization is not working. Rewrite.

## Antigravity Execution
### Prospect Research
```
search_web("[prospect name] [company] recent news funding launches 2025 2026")
search_web("[company name] hiring product updates")
```
For deep mode with multiple prospects, use `browser_subagent` to scrape LinkedIn profiles.

## Message Structure
- **Connection request (LinkedIn):** Max 300 characters. Reference something specific. Never pitch.
- **First message (24-48h after connection):** Thanks + bridge to research signal + value statement + question.
- **Follow-up 1 (Day 7):** New angle — different problem, proof point, or insight.
- **Follow-up 2 (Day 14):** Share something valuable with a soft reconnect.
- **Break-up (Day 21):** Professional close.

## Writing Principles
- Write like a peer, not a vendor. Use contractions.
- Every sentence must earn its place.
- Lead with their world, not yours. "You/your" dominates over "I/we."
- One ask, low friction. Interest-based CTAs beat meeting requests.
- Every message must reference a specific research signal.

## Email Frameworks
- **Observation-Problem-Proof-Ask** — You noticed X, which usually means Y. We helped Z. Interested?
- **Trigger-Insight-Ask** — Congrats on X. That usually creates Y. Curious?
- **Story-Bridge-Ask** — [Similar company] had [problem]. They [solved it]. Relevant?

## Subject Lines
- 2-4 words, lowercase, no punctuation tricks
- Should look like an internal email ("quick question," "re: [their company]")

## Multi-Agent Handoff
- **Before**: `lead-scoring` (strategy agent) prioritizes who to reach out to first
- **After**: `sales-script` (content agent) prepares for the meeting that results from outreach

## Related Skills
- `lead-scoring` — prioritize prospects
- `sales-script` — prepare for the resulting meeting
