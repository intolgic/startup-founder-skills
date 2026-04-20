---
name: earned-media-outreach
description: When the user wants to get press coverage, appear on podcasts, or build relationships with journalists and content creators.
agent: research
tools: [search_web, browser_subagent, write_to_file]
related: [founder-thought-leadership, cold-outreach, content-strategy, launch-strategy]
reads: [startup-context]
outputs: [deliverables/marketing/earned-media-plan.md]
parallelizable: true
---

# Earned Media Outreach

## When to Use
- Getting on relevant podcasts
- Pitching journalists for press coverage
- Building relationships with newsletter writers
- Preparing for media appearances

## Workflow
1. **Identify targets** — Use `search_web` and `browser_subagent` to find relevant podcasts, journalists, and newsletters.
2. **Research each target** — Recent episodes/articles, audience, what they cover.
3. **Craft pitches** — Personalized pitch for each target.
4. **Prepare talking points** — Key messages and soundbites.
5. **Deliver** — Save target list and pitches to `deliverables/marketing/`.

## Antigravity Execution
### Podcast Discovery
```
search_web("[industry] podcasts for founders entrepreneurs 2025")
search_web("[topic] podcast guest applications")
browser_subagent("Navigate to [podcast] website, find guest application form or booking link, extract submission requirements")
```

### Journalist Discovery
```
search_web("[industry] journalists reporters TechCrunch Forbes")
search_web("[topic] press coverage startup stories 2025")
```

## Pitch Structure
1. **Subject line**: Newsworthy hook, not "partnership opportunity"
2. **Why them**: Reference a specific recent episode/article
3. **The angle**: What's the story? (Not "I want to promote my startup")
4. **Credibility**: Why you're qualified to speak on this
5. **The ask**: Specific and low-friction

## Media Types
| Type | Best For | Lead Time |
|------|----------|-----------|
| Podcasts | Deep expertise, storytelling | 4-8 weeks |
| Newsletters | Niche audiences, trust | 2-4 weeks |
| Trade press | Industry credibility | 1-2 weeks |
| Tech press | Funding, launches | 3-7 days |
| Local media | Community building | 1-2 weeks |

## Related Skills
- `founder-thought-leadership` — media builds founder brand
- `cold-outreach` — outreach mechanics apply to media pitches
- `launch-strategy` — earned media is part of launch playbook
