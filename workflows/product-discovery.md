---
name: product-discovery
description: "Help me figure out what to build" — Product discovery sprint from market insight to PRD.
trigger: ["what should we build", "product discovery", "figure out what to build", "validate this idea"]
skills: [market-research, competitive-analysis, review-mining, user-research-synthesis, mvp-scoping, prd-writing]
agents: [research, intelligence, strategy, content]
---

# Product Discovery Workflow

## Execution Flow

```mermaid
graph TD
    A1[Research Agent<br/>market-research] --> D[Strategy Agent<br/>user-research-synthesis]
    A2[Research Agent<br/>competitive-analysis] --> D
    A3[Intelligence Agent<br/>review-mining] --> D
    D --> E[Strategy Agent<br/>mvp-scoping]
    E --> F[Content Agent<br/>prd-writing]
```

## Phase 1: Research (Parallel)
- **market-research**: Size the opportunity
- **competitive-analysis**: Map the landscape
- **review-mining**: Extract pain points from competitor reviews

## Phase 2: Synthesis (Sequential)
- **user-research-synthesis**: Combine market data, competitive intel, and review themes into insights

## Phase 3: Scoping (Sequential)
- **mvp-scoping**: MoSCoW prioritize based on validated insights

## Phase 4: Spec (Sequential)
- **prd-writing**: Write the PRD for the scoped MVP

## Output Package
```
deliverables/product/
├── market-research.md
├── competitive-analysis.md
├── review-mining-report.md
├── user-research-synthesis.md
├── mvp-scope.md
└── prd.md
```
