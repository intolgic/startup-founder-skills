---
name: user-research-synthesis
description: When the user needs to synthesize customer interviews, survey data, and support tickets into insights and personas.
agent: strategy
tools: [sequential-thinking, write_to_file, view_file]
related: [prd-writing, feedback-synthesis, mvp-scoping]
reads: [startup-context]
outputs: [deliverables/product/user-research-synthesis.md]
parallelizable: true
---

# User Research Synthesis

## When to Use
- Founder has conducted customer interviews and needs to extract patterns
- Founder has survey data or support ticket themes to analyze
- Founder needs to build or update customer personas based on real data

## Workflow
1. **Collect raw data** — Use `view_file` to read interview transcripts, survey exports, or support ticket data from the workspace.
2. **Code the data** — Use `sequential-thinking` to tag themes, patterns, and quotes across sources.
3. **Identify patterns** — Group by frequency and severity. Separate needs from wants.
4. **Build personas** — Create data-driven personas based on observed patterns (not demographics).
5. **Map to product implications** — Connect each insight to a product decision.
6. **Deliver the synthesis** — Save to `deliverables/product/`.

## Antigravity Execution
### Data Reading
```
view_file("interviews/interview-1.md")
view_file("surveys/q3-survey-results.csv")
```

### Pattern Analysis
Use `sequential-thinking` with 6-8 thoughts to:
1. List all unique themes mentioned
2. Count frequency per theme
3. Assess severity per theme
4. Identify contradictions between user segments
5. Surface unexpected patterns
6. Prioritize by impact × frequency

## Output Format
- **Theme Matrix**: Theme | Frequency | Severity | Supporting Quotes | Product Implication
- **Persona Cards**: Name, role, key pain, current workaround, desired outcome
- **Insight Highlights**: Top 5 actionable insights with evidence

## Multi-Agent Handoff
- **After**: `mvp-scoping` (strategy agent) uses insights to validate Must Haves
- **After**: `prd-writing` (content agent) uses insights for Background and Market Segments sections

## Related Skills
- `prd-writing` — ground the PRD in real customer data
- `feedback-synthesis` — for analyzing your own product's feedback
- `mvp-scoping` — validate which features are truly Must Have
