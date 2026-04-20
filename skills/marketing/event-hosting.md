---
name: event-hosting
description: When the user wants to host a tech event, meetup, workshop, or community gathering.
agent: content
tools: [write_to_file, search_web, generate_image]
related: [community-discovery, founder-thought-leadership, content-strategy, employer-brand]
reads: [startup-context]
outputs: [deliverables/marketing/event-plan.md]
parallelizable: true
---

# Event Hosting

## When to Use
- Planning a tech meetup, workshop, or community event
- Creating event page copy and run-of-show
- Planning promotion strategy for the event

## Workflow
1. **Define the event** — Topic, format, target audience, size.
2. **Plan logistics** — Venue, date, speakers, sponsors.
3. **Write event page** — Use frameworks below.
4. **Generate visuals** — Use `generate_image` for event branding.
5. **Plan promotion** — Email, social, community channels.
6. **Create run-of-show** — Minute-by-minute timeline.
7. **Plan follow-up** — Post-event email, content, and next event tease.
8. **Deliver** — Save to `deliverables/marketing/`.

## Antigravity Execution
```
search_web("[city] tech meetup venue options")
generate_image("modern tech meetup event banner for [topic] with bold typography")
```

## Event Page Structure
1. **Headline** — Benefit-driven event title
2. **What you'll learn** — 3-5 concrete takeaways
3. **Who it's for** — Target attendee profile
4. **Speakers** — Bios and photos
5. **Schedule** — Timeline
6. **Logistics** — Date, time, venue, food/drink
7. **CTA** — Register button

## Related Skills
- `community-discovery` — find your audience
- `founder-thought-leadership` — events build founder brand
