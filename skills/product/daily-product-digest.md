---
name: daily-product-digest
description: When the user wants to know what's trending on Product Hunt, Hacker News, and Indie Hackers, filtered for relevance to their market.
agent: intelligence
tools: [browser_subagent, search_web, read_url_content, write_to_file]
related: [competitive-analysis, competitor-monitoring]
reads: [startup-context]
outputs: [deliverables/intelligence/daily-digest.md]
parallelizable: true
---

# Daily Product Digest

## When to Use
- Founder wants to know what launched today/this week on Product Hunt or HN
- Founder wants trending launches filtered for their market relevance
- Founder wants to track emerging competitors or adjacent products

## Workflow
1. **Read startup context** — Understand the founder's market, ICP, and competitors for relevance filtering.
2. **Scan Product Hunt** — Use `browser_subagent` to check today's/this week's top launches.
3. **Scan Hacker News** — Use `read_url_content` on HN front page for trending tech products.
4. **Filter for relevance** — Flag launches in the founder's category, adjacent categories, or targeting the same ICP.
5. **Assess threat/opportunity** — For relevant launches: Is this a competitor? A potential partner? A validation signal?
6. **Deliver the digest** — Save to `deliverables/intelligence/`.

## Antigravity Execution
### Product Hunt Scanning
```
browser_subagent("Navigate to producthunt.com, extract today's top 10 launches with names, taglines, upvote counts, and URLs")
```

### Hacker News Scanning
```
read_url_content("https://news.ycombinator.com")
search_web("site:news.ycombinator.com [market category] Show HN")
```

## Output Format
```markdown
## Daily Product Digest — [Date]

### Relevant to Your Market
- **[Product]** — [tagline] | [upvotes/points] | [link]
  - **Relevance**: [why this matters to you]
  - **Assessment**: [competitor / partner / validation / noise]

### Trending (General)
- [Top launches not directly relevant but noteworthy]
```

## Multi-Agent Handoff
- **Triggers**: `competitive-analysis` if a new competitor is detected
- **Feeds into**: `competitor-monitoring` for ongoing tracking

## Related Skills
- `competitive-analysis` — deep dive on newly discovered competitors
- `competitor-monitoring` — ongoing tracking
