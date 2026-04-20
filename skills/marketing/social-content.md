---
name: social-content
description: When the user needs to build a LinkedIn authority system, create social content strategy, or write posts.
agent: content
tools: [write_to_file, search_web, generate_image]
related: [content-strategy, email-marketing, launch-strategy]
reads: [startup-context]
outputs: [deliverables/marketing/social-content.md]
parallelizable: true
---

# Social Content

## When to Use
- Building LinkedIn or Twitter/X content strategy
- Writing individual posts or threads
- Defining content pillars for social media

## Workflow
1. **Define pillars** — 3-5 topics you'll consistently post about.
2. **Research trends** — Use `search_web` for trending topics and formats.
3. **Draft posts** — Follow platform-specific best practices.
4. **Generate visuals** — Use `generate_image` for social graphics.
5. **Build calendar** — Weekly posting schedule.
6. **Deliver** — Save to `deliverables/marketing/`.

## Antigravity Execution
```
search_web("LinkedIn post best practices engagement 2025")
search_web("[topic] trending conversations Twitter LinkedIn")
generate_image("LinkedIn post graphic about [topic] in modern minimalist style")
```

## LinkedIn Post Formats
- **Hook + Story + Lesson**: Personal narrative with business insight
- **List post**: "5 things I learned about [topic]"
- **Contrarian take**: Challenge conventional wisdom with data
- **Behind-the-scenes**: Building in public transparency
- **Data/insight**: Original data or analysis

## Posting Principles
- Hook in the first line (LinkedIn truncates at ~140 chars)
- Line breaks for readability
- End with a question or call-to-engage
- 3-5 posts per week for consistency
- Engage in comments — that's where relationships form

## Related Skills
- `content-strategy` — social is a content channel
- `founder-thought-leadership` — deeper personal brand building
