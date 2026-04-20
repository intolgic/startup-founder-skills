---
name: landing-page
description: When the user needs to create, critique, or optimize a landing page for conversion.
agent: content
tools: [write_to_file, generate_image, search_web, browser_subagent]
related: [content-strategy, seo-technical, cold-outreach]
reads: [startup-context]
outputs: [deliverables/marketing/landing-page.md]
parallelizable: true
---

# Landing Page

## When to Use
- Building a new landing page from scratch
- Optimizing an existing page for conversion
- Critiquing page copy, layout, or CTAs

## Workflow
1. **Define the goal** — What action should visitors take (signup, demo, purchase).
2. **Research** — Use `search_web` for high-converting landing page examples in your category.
3. **Write the copy** — Headline, subheadline, benefits, social proof, CTA.
4. **Design the layout** — Wire up sections with HTML/CSS. Use `generate_image` for hero visuals.
5. **Build** — Use `write_to_file` to create the actual HTML/CSS landing page.
6. **Deliver** — Save to `deliverables/marketing/`.

## Antigravity Execution
### Visual Assets
```
generate_image("modern SaaS landing page hero image for [product category]")
generate_image("social proof section with customer logos and testimonials")
```

### Reference Research
```
search_web("best SaaS landing pages 2025 conversion examples")
browser_subagent("Navigate to [competitor] homepage, capture the layout structure and CTA placement")
```

### Full Page Build
When building a full landing page, create actual HTML/CSS:
```
write_to_file("deliverables/marketing/landing-page/index.html", html)
write_to_file("deliverables/marketing/landing-page/styles.css", css)
```

## Landing Page Structure
1. **Hero** — Headline (benefit-driven, 6-12 words) + subheadline + primary CTA
2. **Social proof bar** — Logos, "Trusted by X companies", press mentions
3. **Problem** — Agitate the pain your ICP feels
4. **Solution** — Show how your product solves it (screenshot/demo)
5. **Benefits** — 3-4 benefit blocks with icons
6. **Social proof** — Testimonials, case study snippets, metrics
7. **Pricing** (optional) — If you show pricing on the landing page
8. **FAQ** — Address top 3-5 objections
9. **Final CTA** — Repeat the primary CTA

## Principles
- One page, one goal, one CTA (repeated)
- Above-the-fold must communicate what you do and why it matters
- Social proof as close to CTAs as possible
- Mobile-first design

## Multi-Agent Handoff
- **After**: `seo-technical` (engineering agent) optimizes the page for search
- **Part of**: GTM Launch workflow

## Related Skills
- `content-strategy` — landing page is part of content ecosystem
- `seo-technical` — technical SEO for the page
