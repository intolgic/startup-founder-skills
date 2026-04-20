---
name: founder-thought-leadership
description: When the user wants to build personal brand, thought leadership, or IP as a founder on Twitter/X or LinkedIn.
agent: content
tools: [search_web, write_to_file, generate_image]
related: [social-content, content-strategy, landing-page]
reads: [startup-context]
outputs: [deliverables/marketing/thought-leadership.md]
parallelizable: true
---

# Founder Thought Leadership

## When to Use
- Building founder IP and personal brand
- Creating original frameworks or contrarian takes
- Building in public strategy
- Growing founder's following on X or LinkedIn

## Workflow
1. **Define positioning** — What unique perspective does the founder bring?
2. **Research trending topics** — Use `search_web` for current conversations.
3. **Develop IP** — Original frameworks, mental models, or data-driven insights.
4. **Draft content** — Posts, threads, or articles.
5. **Generate visuals** — Use `generate_image` for framework diagrams.
6. **Deliver** — Save to `deliverables/marketing/`.

## Antigravity Execution
```
search_web("[topic] trending conversations Twitter LinkedIn founder")
search_web("[industry] hot takes contrarian opinions 2025")
generate_image("framework diagram for [concept name] in clean infographic style")
```

## Content Categories
- **Original frameworks**: Name a concept, create a visual, make it quotable
- **Contrarian takes**: Challenge conventional wisdom with data or experience
- **Building in public**: Revenue, user, and learning milestones
- **Founder lessons**: Mistakes made, lessons learned
- **Industry analysis**: Trends with your unique take

## Principles
- Consistency > virality: Post 4-5x/week minimum
- Develop 2-3 signature topics you become known for
- Share specifics, not generalities: "$42K MRR" not "growing fast"
- Engage with others' content — give before you ask
- Repurpose: tweet → thread → blog → newsletter → talk

## Related Skills
- `social-content` — broader social media strategy
- `content-strategy` — thought leadership is a content pillar
