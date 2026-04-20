---
name: gtm-launch
description: "Help me launch this product" — Full go-to-market orchestration across research, strategy, and content agents.
trigger: ["launch this product", "go to market", "GTM plan", "product launch", "Product Hunt launch"]
skills: [market-research, competitive-analysis, community-discovery, launch-strategy, landing-page, email-marketing, social-content, earned-media-outreach, sentiment-monitoring]
agents: [research, strategy, content, intelligence]
---

# GTM Launch Workflow

## Overview
Coordinates a full product launch from market research through post-launch monitoring.

## Execution Flow

```mermaid
graph TD
    A[Research Agent<br/>market + competitive + community] --> B[Strategy Agent<br/>launch-strategy]
    B --> C1[Content Agent<br/>landing-page]
    B --> C2[Content Agent<br/>email-marketing]
    B --> C3[Content Agent<br/>social-content]
    B --> C4[Research → Content<br/>earned-media-outreach]
    C1 --> D[Launch Package]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E[Intelligence Agent<br/>sentiment-monitoring]
```

## Phase 1: Research (Parallel)
- **market-research**: TAM/SAM, trends, buyer signals
- **competitive-analysis**: How competitors position, price, message
- **community-discovery**: Where the target audience hangs out

## Phase 2: Strategy (Sequential)
- **launch-strategy**: Select launch type, build timeline, plan content sequence

## Phase 3: Content (Parallel)
- **landing-page**: Build the sales/launch page with visuals
- **email-marketing**: Write the launch email sequence
- **social-content**: Create social posts for each launch phase
- **earned-media-outreach**: Find and pitch podcasts/press

## Phase 4: Post-Launch (Ongoing)
- **sentiment-monitoring**: Monitor reviews, mentions, and reactions

## Output Package
```
deliverables/marketing/
├── market-research.md
├── competitive-analysis.md
├── community-list.md
├── launch-plan.md
├── landing-page/
│   ├── index.html
│   └── styles.css
├── email-campaign.md
├── social-content.md
└── earned-media-plan.md
```
