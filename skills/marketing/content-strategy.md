---
name: content-strategy
description: When the user needs to plan, prioritize, or structure a content program.
agent: strategy
tools: [search_web, sequential-thinking, write_to_file]
related: [seo-technical, social-content, email-marketing]
reads: [startup-context]
outputs: [deliverables/marketing/content-strategy.md]
parallelizable: true
---

# Content Strategy

## When to Use
- Planning a content program from scratch
- Identifying content pillars and topics
- Building an editorial calendar
- Mapping content to buyer journey stages

## Workflow
1. **Define audience** — Who you're creating content for and what they care about.
2. **Research keywords** — Use `search_web` for SEO keyword opportunities.
3. **Define pillars** — Use `sequential-thinking` to identify 3-5 content pillars.
4. **Map to funnel** — Awareness (blog, social), consideration (case studies, comparisons), decision (demo, pricing).
5. **Build calendar** — Monthly editorial calendar with topics, formats, channels.
6. **Deliver** — Save to `deliverables/marketing/`.

## Antigravity Execution
```
search_web("[topic] blog ideas content marketing startup 2025")
search_web("[ICP role] what they read search for learn about")
search_web("site:ahrefs.com OR site:semrush.com [keyword] search volume")
```

## Content Pillar Framework
- **Pillar 1**: Educational content about the problem you solve
- **Pillar 2**: Product-led content showing your solution
- **Pillar 3**: Industry thought leadership and trends
- **Pillar 4**: Customer stories and social proof
- **Pillar 5**: Building in public / founder journey

## Related Skills
- `seo-technical` — optimize content for search
- `social-content` — distribute content on social channels
- `email-marketing` — distribute content via email
