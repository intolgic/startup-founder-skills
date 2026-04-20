---
name: competitor-monitoring
description: When the user wants to set up ongoing tracking of competitor activity — pricing changes, feature launches, hiring signals, content, or public mentions.
agent: intelligence
tools: [browser_subagent, search_web, read_url_content, write_to_file]
related: [competitive-analysis, daily-product-digest, review-mining, market-research]
reads: [startup-context]
outputs: [deliverables/intelligence/competitor-brief.md]
parallelizable: true
---

# Competitor Monitoring

## When to Use
- Founder wants to know when competitors change pricing, ship features, or raise funding
- Founder wants a recurring "what changed this week" scan
- Founder wants to detect strategic shifts from competitor job postings or content

## Workflow
1. **Define monitoring surface** — For each competitor: pricing page, changelog, job postings, blog, social media, review sites, funding/press.
2. **Set up monitoring stack** — Recommend automated tools (Google Alerts, Visualping) + manual weekly scans.
3. **Run the scan** — Use `browser_subagent` and `search_web` to check all sources.
4. **Analyze signals** — What changed, what it signals, threat level, recommended action.
5. **Generate the report** — Save to `deliverables/intelligence/`.

## Antigravity Execution
### Browser Scanning
```
browser_subagent("Navigate to [competitor]/pricing, extract all plan names and prices")
browser_subagent("Navigate to [competitor]/changelog, extract the 5 most recent entries")
browser_subagent("Navigate to [competitor] careers page, count open roles by department")
```

### News & Social Scanning
```
search_web("[competitor] news funding announcement 2025 2026")
search_web("[competitor] new feature launch product update")
```

## Reading Job Postings as Strategy Signals
| Role Type | What It Signals |
|-----------|----------------|
| Enterprise AEs | Moving upmarket |
| DevRel / Community Manager | Developer ecosystem investment |
| ML/AI Engineers | Building AI features |
| International roles | Expanding to new markets |
| Lots of support hires | Scaling fast or struggling with quality |

## Threat Level Framework
- **None**: Routine activity, no impact on you
- **Watch**: Interesting, could affect you in 3-6 months
- **Respond**: Directly affects your positioning — needs a plan within 2 weeks
- **Urgent**: Directly competing feature or undercuts your pricing — immediate response

## Output Format
```markdown
## Competitor Intel Brief — Week of [Date]

### Summary
[1-2 sentence overview]

### Changes Detected
**[Competitor A]**
- **What changed:** [factual]
- **Signal:** [interpretation]
- **Threat level:** [None/Watch/Respond/Urgent]
- **Recommended action:** [action]

### Job Posting Signals
| Competitor | New Roles | Signal |
|-----------|-----------|--------|

### Action Items
- [ ] [Specific action]
```

## Multi-Agent Handoff
- **Initial setup**: `competitive-analysis` (research agent) for the one-time deep dive
- **Ongoing**: This skill runs periodically as intelligence agent

## Related Skills
- `competitive-analysis` — initial deep dive and periodic refresh
- `daily-product-digest` — broader market monitoring
- `review-mining` — competitor sentiment on review platforms
