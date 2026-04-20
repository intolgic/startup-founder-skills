---
name: tech-stack-eval
description: When the user needs to choose between technologies, frameworks, or tools — or compare X vs Y.
agent: engineering
tools: [search_web, mcp_context7, sequential-thinking, write_to_file]
related: [architecture-design, cicd-setup]
reads: [startup-context]
outputs: [deliverables/engineering/tech-stack-eval.md]
parallelizable: true
---

# Tech Stack Evaluation

## When to Use
- Choosing a framework, database, or hosting provider
- Comparing two or more technologies
- Evaluating whether to migrate from one technology to another
- Calculating TCO for infrastructure decisions

## Workflow
1. **Define requirements** — What the technology needs to do, constraints, team experience.
2. **Research options** — Use `search_web` for benchmarks and comparisons. Use `mcp_context7` for current documentation.
3. **Build decision matrix** — Use `sequential-thinking` for weighted scoring across dimensions.
4. **TCO calculation** — Infrastructure costs, developer time, migration costs, opportunity costs.
5. **Produce recommendation** — With trade-offs table and confidence level.
6. **Deliver** — Save to `deliverables/engineering/`.

## Antigravity Execution
### Research Phase
```
search_web("[tech A] vs [tech B] comparison 2025 2026 benchmarks")
search_web("[tech A] production experience scaling issues")
mcp_context7("[tech A] getting started features capabilities")
mcp_context7("[tech B] getting started features capabilities")
```

### Decision Matrix
Use `sequential-thinking` to:
1. List evaluation dimensions (performance, DX, ecosystem, cost, hiring)
2. Weight dimensions by importance to this specific project
3. Score each option per dimension with evidence
4. Calculate weighted totals
5. Identify the recommendation with confidence level

## Evaluation Dimensions
| Dimension | What to Assess |
|-----------|---------------|
| Performance | Benchmarks, latency, throughput |
| Developer Experience | Learning curve, documentation, tooling |
| Ecosystem | Libraries, community, integrations |
| Hiring | Pool size, salary expectations |
| Cost | Licensing, infrastructure, migration |
| Maturity | Stability, breaking changes, LTS |

## Multi-Agent Handoff
- **Before**: `architecture-design` defines the architecture that constrains technology choices
- **After**: `cicd-setup` implements the chosen technology in the pipeline

## Related Skills
- `architecture-design` — system design constrains tech choices
- `cicd-setup` — implement chosen tech in CI/CD
