---
name: employer-brand
description: When the user needs to build employer branding — careers page copy, team culture docs, and engineering blog posts.
agent: content
tools: [write_to_file, generate_image, search_web]
related: [job-description, sourcing-outreach]
reads: [startup-context]
outputs: [deliverables/recruiting/employer-brand.md]
parallelizable: true
---

# Employer Brand

## When to Use
- Founder needs careers page copy
- Founder wants to write an engineering blog post to attract candidates
- Founder needs a culture document or team values page

## Workflow
1. **Read context** — Company stage, team, culture, tech stack.
2. **Research benchmarks** — Use `search_web` for best-in-class startup careers pages.
3. **Draft content** — Careers page, culture doc, or blog post following principles below.
4. **Generate visuals** — Use `generate_image` for team/culture imagery.
5. **Deliver** — Save to `deliverables/recruiting/`.

## Antigravity Execution
### Visual Asset Generation
```
generate_image("modern startup careers page hero image showing collaborative team workspace")
```

### Reference Research
```
search_web("best startup careers pages 2025 examples")
search_web("engineering blog post examples attract candidates")
```

## Content Types
- **Careers Page**: Hook (why work here) + Values + Open Roles + Team + Benefits
- **Culture Doc**: How you work, decision-making style, communication norms
- **Engineering Blog**: Technical challenges you're solving, stack decisions, day-in-the-life

## Principles
- Show don't tell: "We shipped 47 features last quarter" > "We move fast"
- Be honest about tradeoffs: early-stage means ambiguity, broad roles, limited resources
- Feature real team members and their work

## Multi-Agent Handoff
- **Supports**: `job-description` and `sourcing-outreach` — brand content makes outreach more effective

## Related Skills
- `job-description` — the roles being promoted
- `sourcing-outreach` — outreach that links to brand content
