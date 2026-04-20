---
name: community-discovery
description: When the user wants to find Slack groups, Discord servers, Reddit communities, or forums where their target audience hangs out.
agent: research
tools: [search_web, browser_subagent, write_to_file]
related: [cold-outreach, content-strategy, launch-strategy, landing-page]
reads: [startup-context]
outputs: [deliverables/marketing/community-list.md]
parallelizable: true
---

# Community Discovery

## When to Use
- Finding relevant online communities for distribution
- Identifying where target customers discuss problems you solve
- Planning community-based marketing or launch strategy

## Workflow
1. **Define ICP** — Who you're looking for and what they discuss.
2. **Search for communities** — Use `search_web` and `browser_subagent` to find communities.
3. **Evaluate each community** — Size, activity level, relevance, rules about promotion.
4. **Plan engagement** — How to add value before promoting.
5. **Deliver** — Save community list to `deliverables/marketing/`.

## Antigravity Execution
```
search_web("[ICP role] Slack communities groups 2025")
search_web("[topic] Discord servers communities")
search_web("site:reddit.com [topic] subreddit")
browser_subagent("Search for [topic] on Slack community directories, extract group names, member counts, and join links")
```

## Community Types
| Platform | Best For | Discovery Method |
|----------|----------|-----------------|
| Slack | Professional communities, niche topics | Google "join [topic] Slack" |
| Discord | Developer, gaming, crypto communities | Disboard.org, Google |
| Reddit | Any topic, high engagement | Search subreddits |
| Indie Hackers | Founders, makers | indiehackers.com/groups |
| LinkedIn Groups | B2B professional groups | LinkedIn search |

## Engagement Principles
- Add value for 2-4 weeks before mentioning your product
- Answer questions, share insights, help others
- Never spam — one bad impression ruins the channel forever
- Be transparent about being a founder when relevant

## Related Skills
- `cold-outreach` — outreach mechanics
- `launch-strategy` — community seeding for launches
