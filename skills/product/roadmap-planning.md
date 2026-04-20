---
name: roadmap-planning
description: When the user needs to build or update a product roadmap with timeline views, dependencies, and milestones.
agent: strategy
tools: [sequential-thinking, write_to_file]
related: [prd-writing, mvp-scoping]
reads: [startup-context]
outputs: [deliverables/product/roadmap.md]
parallelizable: true
---

# Roadmap Planning

## When to Use
- Founder needs to create or update a product roadmap
- Founder needs to plan the next quarter's priorities
- Founder needs to communicate timeline to stakeholders or investors

## Workflow
1. **Gather inputs** — Read startup-context for goals. Collect initiatives, constraints, team capacity.
2. **Prioritize** — Use RICE (Reach × Impact × Confidence / Effort) or ICE scoring.
3. **Identify dependencies** — Map which items block others.
4. **Sequence** — Use `sequential-thinking` to find critical path and optimize sequence.
5. **Create timeline** — Produce a mermaid Gantt chart or timeline view.
6. **Define milestones** — Key checkpoints with success criteria.
7. **Document** — Save to `deliverables/product/`.

## Antigravity Execution
### Mermaid Gantt Output
Generate a mermaid Gantt diagram directly in the deliverable:
```mermaid
gantt
    title Product Roadmap Q2 2026
    dateFormat YYYY-MM-DD
    section Core
    Feature A :a1, 2026-04-01, 30d
    Feature B :after a1, 20d
```

### Prioritization Analysis
Use `sequential-thinking` to score each initiative and sequence optimally.

## Roadmap Horizons
- **Now** (this sprint/month): Committed, in progress
- **Next** (next 1-3 months): Planned, scoped, ready to start
- **Later** (3-6 months): Directional, subject to learnings
- **Exploring** (6+ months): Hypotheses, requires validation

## Best Practices
- Outcome-based: "Reduce onboarding time by 50%" not "Build wizard flow"
- Time horizons, not exact dates (except for committed items)
- Review and re-prioritize at least monthly
- Include technical debt and infrastructure items

## Multi-Agent Handoff
- **Before**: `mvp-scoping` (strategy agent) defines what's in v1 vs later
- **Before**: `prd-writing` (content agent) specs individual items
- **After**: Content agent writes investor-facing roadmap for pitch deck

## Related Skills
- `prd-writing` — spec individual roadmap items
- `mvp-scoping` — define v1 scope
