---
name: review-mining
description: When the user wants to research customer pain points using review platforms like Trustpilot, G2, Capterra, or app stores.
agent: intelligence
tools: [browser_subagent, search_web, write_to_file]
related: [competitive-analysis, user-research-synthesis, feedback-synthesis, cold-outreach]
reads: [startup-context]
outputs: [deliverables/product/review-mining-report.md]
parallelizable: true
---

# Review Mining

## When to Use
- Understand real user pain points for a market or competitor product
- Get voice-of-customer language for copy, emails, or pitch decks
- Validate a product idea by finding recurring complaints
- Identify gaps competitors aren't solving

## Workflow
1. **Define scope** — 3-5 competitors/products and which platforms (B2B→G2/Capterra, B2C→Trustpilot/App Store, DevTools→Reddit/HN).
2. **Collect reviews** — Use `browser_subagent` to scrape 1-3 star reviews (pain points) and 4-5 star reviews (what users love). Focus on last 12 months.
3. **Extract pain point themes** — Categorize by theme with verbatim quotes, frequency, severity.
4. **Extract switching triggers** — Reviews where users say why they left or are considering leaving.
5. **Extract jobs to be done** — From positive reviews, what users are actually hiring the product for.
6. **Map to opportunities** — Cross-reference pain points against your capabilities.
7. **Deliver** — Save to `deliverables/product/`.

## Antigravity Execution
### Browser Scraping
```
browser_subagent("Navigate to G2.com, search for [competitor], go to reviews, filter by 1-3 stars, extract the first 20 reviews with text, rating, and date")
browser_subagent("Navigate to Trustpilot.com/review/[competitor], extract recent negative reviews")
```

### Supplementary Search
```
search_web("[competitor] complaints problems Reddit")
search_web("[competitor] vs [alternative] switching reasons")
```

## Where to Mine by Product Type
| Product Type | Best Sources |
|-------------|-------------|
| B2B SaaS | G2, Capterra, TrustRadius |
| B2C / Consumer | Trustpilot, App Store, Play Store |
| Developer Tools | Reddit, Hacker News, GitHub Issues |
| E-commerce | Trustpilot, Amazon reviews |
| Any | Twitter/X complaints, Reddit threads |

## Review Analysis Principles
- 1-2 star reviews reveal deal-breakers and switching triggers
- 3 star reviews reveal "good enough but frustrated" — the most persuadable users
- 4-5 star reviews reveal what users truly value
- **Verbatim language is the output** — exact words become headlines, email subjects, ad copy

## Multi-Agent Handoff
- **After**: `cold-outreach` (content agent) uses voice-of-customer language in prospecting
- **After**: `competitive-analysis` (research agent) for broader competitor research

## Related Skills
- `competitive-analysis` — broader competitor research
- `user-research-synthesis` — synthesizing your own customer interviews
- `feedback-synthesis` — analyzing your own users' feedback
- `cold-outreach` — use voice-of-customer language in prospecting
