---
name: growth-engine
description: "Build our growth engine" — Ongoing growth orchestration across content, engineering, and intelligence.
trigger: ["build growth engine", "growth strategy", "scale our marketing", "growth plan"]
skills: [content-strategy, lead-scoring, social-content, email-marketing, founder-thought-leadership, seo-technical, competitor-monitoring, sentiment-monitoring]
agents: [strategy, content, engineering, intelligence]
---

# Growth Engine Workflow

## Execution Flow

```mermaid
graph TD
    A1[Strategy Agent<br/>content-strategy] --> C1[Content Agent<br/>social-content]
    A1 --> C2[Content Agent<br/>email-marketing]
    A1 --> C3[Content Agent<br/>founder-thought-leadership]
    A2[Strategy Agent<br/>lead-scoring] --> C4[ICP-driven targeting]
    B[Engineering Agent<br/>seo-technical] --> D[Optimized channels]
    C1 --> D
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E1[Intelligence Agent<br/>competitor-monitoring]
    D --> E2[Intelligence Agent<br/>sentiment-monitoring]
```

## Phase 1: Strategy Foundation (Parallel)
- **content-strategy**: Define pillars, calendar, channels
- **lead-scoring**: Define ICP and scoring model for lead quality

## Phase 2: Content Production (Parallel)
- **social-content**: Create social posts and graphics
- **email-marketing**: Build email sequences
- **founder-thought-leadership**: Develop founder IP content

## Phase 3: Technical Optimization
- **seo-technical**: Audit and optimize for search

## Phase 4: Ongoing Intelligence
- **competitor-monitoring**: Track competitor moves
- **sentiment-monitoring**: Monitor your brand

## Output Package
```
deliverables/marketing/
├── content-strategy.md
├── social-content.md
├── email-campaign.md
├── thought-leadership.md
├── seo-audit.md
deliverables/sales/
├── lead-scoring-model.md
deliverables/intelligence/
├── competitor-brief.md
└── sentiment-report.md
```
