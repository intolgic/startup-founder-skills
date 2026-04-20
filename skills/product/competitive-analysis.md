---
name: competitive-analysis
description: When the user needs to research competitors — feature comparison, positioning analysis, pricing benchmarks, and market mapping.
agent: research
tools: [search_web, read_url_content, browser_subagent, write_to_file]
related: [market-research, competitor-monitoring, review-mining]
reads: [startup-context]
outputs: [deliverables/product/competitive-analysis.md]
parallelizable: true
---

# Competitive Analysis

## When to Use
- Founder needs a competitor landscape overview
- Founder preparing positioning or pricing strategy
- Pre-fundraising competitive landscape for pitch deck
- Product team needs feature comparison matrix

## Workflow
1. **Define scope** — Which competitors, what dimensions (features, pricing, positioning, funding, team).
2. **Research each competitor** — Use parallel `search_web` calls, `read_url_content` for pricing and feature pages, `browser_subagent` for dynamic pages.
3. **Build feature comparison matrix** — Weighted by importance to ICP.
4. **Analyze positioning** — How each competitor describes themselves, who they target, what they emphasize.
5. **Benchmark pricing** — Extract pricing tiers, per-seat costs, enterprise vs self-serve.
6. **Map funding and team** — Crunchbase data, team size, recent hires signaling strategy.
7. **Identify gaps and opportunities** — Where competitors are weak, where you can differentiate.
8. **Deliver** — Save to `deliverables/product/`.

## Antigravity Execution
### Parallel Research
```
search_web("[competitor 1] features pricing 2025 2026")
search_web("[competitor 2] features pricing 2025 2026")
search_web("[competitor 3] funding team size recent news")
```

### Deep Page Scraping
```
read_url_content("https://[competitor].com/pricing")
read_url_content("https://[competitor].com/features")
browser_subagent("Navigate to [competitor] pricing page, extract all plan names, prices, and included features")
```

## Output Format
- **Feature Comparison Matrix**: Feature | Us | Competitor A | Competitor B | Importance to ICP
- **Pricing Benchmark Table**: Plan tiers, pricing, key limitations
- **Positioning Map**: How each company describes itself and who they target
- **Funding/Team Summary**: Funding raised, team size, recent key hires
- **Opportunity Analysis**: Gaps and differentiators

## Multi-Agent Handoff
- **After**: `pitch-deck` (content agent) uses competitive analysis for the Competition slide
- **After**: `cold-outreach` (content agent) uses differentiators in prospecting messages
- **Ongoing**: `competitor-monitoring` (intelligence agent) tracks changes over time

## Related Skills
- `market-research` — broader market context
- `competitor-monitoring` — ongoing tracking after initial analysis
- `review-mining` — customer sentiment about competitors
