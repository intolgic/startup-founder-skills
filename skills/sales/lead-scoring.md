---
name: lead-scoring
description: When a founder needs to qualify inbound leads, define ICP, build a lead scoring model, set MQL criteria, or route prospects. Activate for lead scoring, ICP, MQL, SQL, pipeline design.
agent: strategy
tools: [sequential-thinking, write_to_file, search_web]
related: [cold-outreach, sales-script]
reads: [startup-context]
outputs: [deliverables/sales/lead-scoring-model.md]
parallelizable: true
---

# Lead Scoring

## When to Use
Activate when a founder needs to evaluate inbound prospects, build qualification workflows, score and route leads, or establish MQL/SQL definitions.

## Workflow
1. **Load ICP and configuration** — Read startup-context. Establish qualification criteria.
2. **Parse lead data** — Accept leads in any format. Flag data gaps.
3. **Check pipeline overlap** — Existing customers → upsell. Active deals → coordinate. Competitors → auto-disqualify.
4. **Score company fit** — Size, industry, stage, geography, use case alignment.
5. **Score person fit** — Title, seniority, department, decision-making authority.
6. **Score use case alignment** — Map inferred intent to product capabilities.
7. **Generate composite score and verdict** — Use `sequential-thinking` for scoring model design.
8. **Export structured output** — Save to deliverables.

## Antigravity Execution
### Scoring Model Design
Use `sequential-thinking` to:
1. Define dimensions and weights based on closed-won data
2. Set threshold values for each tier
3. Validate with counter-examples
4. Produce the model

### ICP Research
```
search_web("[industry] ideal customer profile B2B SaaS benchmarks")
```

## Verdict Categories
| Verdict | Score | Action |
|---------|-------|--------|
| **Qualified — Hot** | 85-100 | Immediate sales outreach |
| **Qualified — Warm** | 75-84 | Active pursuit within 24 hours |
| **Borderline** | 50-74 | Human review required |
| **Near Miss** | 30-49 | Nurture sequence |
| **Disqualified** | 0-29 | Polite decline |

## Key Principles
- Score unknown dimensions at 30 points (not zero — absence ≠ mismatch)
- Inbound intent tips borderline cases toward qualification
- Dual-threshold MQL: BOTH fit AND engagement required
- Recalibrate quarterly against closed-won data
- Speed-to-lead: Contact within 5 minutes is 21x more likely to qualify

## Multi-Agent Handoff
- **After**: `cold-outreach` (content agent) uses ICP and scoring to prioritize outreach
- **After**: `sales-script` (content agent) uses pipeline stages for the right script

## Related Skills
- `cold-outreach` — prioritize who to reach out to first
- `sales-script` — prepare the right script for each stage
