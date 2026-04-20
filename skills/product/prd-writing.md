---
name: prd-writing
description: When the user needs to define a product feature, write a product requirements document, or translate an idea into a structured spec.
agent: content
tools: [write_to_file, search_web, sequential-thinking]
related: [roadmap-planning, mvp-scoping]
reads: [startup-context]
outputs: [deliverables/product/prd.md]
parallelizable: true
---

# PRD Writing

## When to Use
Activate when a founder or PM needs to turn a product idea, feature request, or strategic initiative into a structured Product Requirements Document.

## Workflow
1. **Clarify scope level** — Lightweight PRD (2-3 pages) or full PRD (5-8 pages). Default lightweight if pre-PMF.
2. **Gather inputs** — Problem statement, target users, research, success criteria, constraints.
3. **Draft the 8-section PRD** — Use the template below.
4. **Flag assumptions** — List key assumptions with supporting evidence and invalidation criteria.
5. **Review and refine** — Save to `deliverables/product/`.

## Antigravity Execution
### Competitive Context Research
```
search_web("[competitor] [feature] how it works")
search_web("[product category] best practices UX patterns")
```

### Deep Feature Analysis
Use `sequential-thinking` to work through edge cases, trade-offs, and phased rollout design.

## 8-Section PRD Template
1. **Summary** — 2-3 sentence overview of what and why.
2. **Contacts** — Key stakeholders with roles.
3. **Background** — Why now, what changed, competitive context.
4. **Objective** — SMART success metrics. Format: "Enable [users] to [action] resulting in [outcome]."
5. **Market Segment(s)** — Define by problems and needs, not demographics.
6. **Value Proposition(s)** — Jobs addressed, gains provided, pains eliminated.
7. **Solution** — Features, UX, wireframes, edge cases (enumerate at least 5), out-of-scope items.
8. **Release** — Phased rollout with relative timeframes, feature flags, rollback criteria.

## Best Practices
- Problem before solution — 40% of document on "why" before "what"
- One objective, not five — split multiple objectives into separate PRDs
- Data-driven specificity — "Increase D7 retention from 25% to 35%" not "improve retention"
- Explicit out-of-scope list — prevents scope creep
- Living document — state version and last-updated date

## Multi-Agent Handoff
- **Before**: `mvp-scoping` (strategy agent) defines what to include in v1
- **Before**: `user-research-synthesis` (strategy agent) grounds the PRD in customer data
- **After**: `roadmap-planning` (strategy agent) slots the initiative into the broader roadmap

## Related Skills
- `roadmap-planning` — slot initiative into roadmap
- `mvp-scoping` — determine v1 scope
- `user-research-synthesis` — ground PRD in customer data
