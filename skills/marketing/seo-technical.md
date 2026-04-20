---
name: seo-technical
description: When the user needs a technical SEO audit, on-page optimization, or help with crawlability and performance.
agent: engineering
tools: [run_command, browser_subagent, view_file, grep_search, write_to_file, search_web]
related: [content-strategy, landing-page]
reads: [startup-context]
outputs: [deliverables/marketing/seo-audit.md]
parallelizable: true
---

# SEO Technical

## When to Use
- Technical SEO audit for a website
- Fixing crawlability, indexation, or Core Web Vitals issues
- On-page optimization (meta tags, schema markup, heading structure)

## Workflow
1. **Run Lighthouse audit** — Use `run_command` for performance and SEO scores.
2. **Check meta tags** — Use `grep_search` or `view_file` on HTML files.
3. **Crawl analysis** — Use `browser_subagent` to check for broken links, redirect chains.
4. **Schema markup** — Verify structured data.
5. **Research best practices** — Use `search_web` for current SEO guidelines.
6. **Produce audit report** — Save to `deliverables/marketing/`.

## Antigravity Execution
```
run_command("npx lighthouse [url] --output=json --chrome-flags='--headless'")
grep_search(".", "<title>|<meta name=\"description\"", includes=["*.html", "*.tsx", "*.jsx"])
grep_search(".", "alt=\"\"|alt=''", includes=["*.html", "*.tsx"])  # Missing alt text
browser_subagent("Navigate to [url], check for broken links, missing images, and redirect chains")
search_web("technical SEO checklist 2025 Core Web Vitals")
```

## SEO Checklist
- [ ] Title tags (unique, 50-60 chars, keyword-rich)
- [ ] Meta descriptions (unique, 150-160 chars, compelling)
- [ ] One H1 per page with keyword
- [ ] Semantic HTML5 elements
- [ ] Image alt text
- [ ] Schema markup (Organization, Product, FAQ)
- [ ] Sitemap.xml and robots.txt
- [ ] Canonical tags
- [ ] Mobile-responsive
- [ ] Core Web Vitals (LCP < 2.5s, FID < 100ms, CLS < 0.1)

## Related Skills
- `content-strategy` — SEO informs content planning
- `landing-page` — optimize pages for search
