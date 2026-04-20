---
name: feedback-synthesis
description: When the user needs to analyze, categorize, or extract actionable insights from customer feedback.
agent: strategy
tools: [sequential-thinking, write_to_file, view_file]
related: [user-research-synthesis, churn-analysis, prd-writing]
reads: [startup-context]
outputs: [deliverables/customer-success/feedback-synthesis.md]
parallelizable: true
---

# Feedback Synthesis

## When to Use
- Analyzing feature requests across multiple sources
- Categorizing customer feedback themes
- Prioritizing what to build based on customer input

## Workflow
1. **Collect feedback** — Use `view_file` to read feedback data from workspace.
2. **Categorize themes** — Use `sequential-thinking` for systematic theme extraction.
3. **Score by impact** — Frequency × revenue impact × strategic alignment.
4. **Map to roadmap** — Connect themes to existing roadmap items.
5. **Deliver** — Save to `deliverables/customer-success/`.

## Output Format
| Theme | Frequency | Revenue Impact | Customer Quotes | Recommendation |
|-------|-----------|---------------|-----------------|----------------|

## Related Skills
- `user-research-synthesis` — for interview data specifically
- `churn-analysis` — when feedback reveals churn drivers
- `prd-writing` — turning feedback insights into PRDs
