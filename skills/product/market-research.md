---
name: market-research
description: When the user needs to size a market (TAM/SAM/SOM), identify trends, or validate market hypotheses.
agent: research
tools: [search_web, read_url_content, write_to_file, sequential-thinking]
related: [competitive-analysis, mvp-scoping]
reads: [startup-context]
outputs: [deliverables/product/market-research.md]
parallelizable: true
---

# Market Research

## When to Use
- Founder needs TAM/SAM/SOM for a pitch deck or business plan
- Founder wants to validate a market hypothesis
- Founder needs to identify market trends and growth drivers

## Workflow
1. **Define the market** — What category, what geography, what customer segment.
2. **Top-down sizing** — Use `search_web` to find industry reports, market size estimates.
3. **Bottom-up sizing** — Calculate from: # of potential customers × average contract value.
4. **Validate with triangulation** — Cross-reference 2-3 sources. Use `sequential-thinking` to reconcile differences.
5. **Identify trends** — What's growing, what's shrinking, what's changing.
6. **Map market dynamics** — Buyer power, supplier power, substitutes, new entrants, rivalry.
7. **Deliver** — Save to `deliverables/product/`.

## Antigravity Execution
### Market Data Research
```
search_web("[market category] market size TAM 2025 2026 forecast")
search_web("[market category] growth rate trends drivers")
search_web("[market category] number of companies addressable market")
read_url_content("[industry report URL]")
```

### Bottom-Up Calculation
Use `sequential-thinking` to build a credible bottom-up model:
1. Define the target customer segment
2. Estimate the number of potential customers
3. Estimate average deal size / contract value
4. Calculate SAM = customers × deal size
5. Apply penetration rate for SOM

## TAM/SAM/SOM Framework
- **TAM**: Total revenue opportunity if 100% market share (useful for investor context)
- **SAM**: Segment you can realistically serve with current product and GTM
- **SOM**: Share you can capture in 2-3 years given competition and resources

## Best Practices
- Bottom-up > top-down. Investors distrust "the market is $X trillion."
- Cite specific sources with publication dates
- Show your math — make assumptions explicit
- Compare to analogous markets if direct data is sparse

## Multi-Agent Handoff
- **After**: `pitch-deck` (content agent) uses TAM/SAM/SOM for Market Size slide
- **After**: `mvp-scoping` (strategy agent) uses market data to validate target segment

## Related Skills
- `competitive-analysis` — competitor landscape within the market
- `mvp-scoping` — market data validates target segment selection
