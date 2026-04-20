---
name: launch-strategy
description: When the user needs to plan or execute a product launch — pre-launch content, launch funnels, cart mechanics.
agent: strategy
tools: [sequential-thinking, write_to_file, search_web]
related: [content-strategy, social-content, email-marketing, landing-page]
reads: [startup-context]
outputs: [deliverables/marketing/launch-plan.md]
parallelizable: false
---

# Launch Strategy

## When to Use
- Planning a launch for a new product or major feature
- Designing a pre-launch content sequence
- Deciding between seed launch, internal launch, JV launch, or evergreen

## Workflow
1. **Define the offer** — What's being sold, transformation, price, bonuses. Perceived value should be 10x+ price.
2. **Select launch type** — Seed (small list, validate), Internal (own list, full sequence), JV (affiliate partners), Evergreen (automated).
3. **Build launch list** — Dedicated opt-in for hottest prospects.
4. **Create pre-launch content (PLC)** — 3-4 pieces using Sideways Sales Letter.
5. **Write email sequence** — PLC releases, cart open, mid-launch proof, final push, cart close.
6. **Build sales page** — Via `landing-page` skill.
7. **Execute** — Release PLCs, open cart, engage, close.

## Antigravity Execution
Use `sequential-thinking` for launch type selection and timeline planning.
```
search_web("product launch strategy SaaS 2025 best practices")
search_web("Product Hunt launch guide tips 2025")
```

## Pre-Launch Content (Sideways Sales Letter)
- **PLC 1: The Opportunity** — Why now? What is possible? Proof and results.
- **PLC 2: The Transformation** — Case studies, before/after. Handle "Is this for me?"
- **PLC 3: The Ownership Experience** — Walk through the product. Testimonials. Handle "Can I do this?"
- **PLC 4: The Offer** — Full value stack, bonuses, guarantee, CTA with urgency.

## Launch Timeline
| Phase | Timing | Activities |
|-------|--------|------------|
| Pre-Pre-Launch | 4-6 weeks before | Seed idea, build launch list |
| PLC 1 | 10-14 days before | Release Opportunity content |
| PLC 2 | 7-10 days before | Release Transformation content |
| PLC 3 | 4-7 days before | Release Ownership content |
| Cart Open | Launch day | Release Offer |
| Cart Open | Days 1-3 | Daily emails, testimonials |
| Final Push | Days 4-5 | Multiple daily emails, urgency |
| Cart Close | Days 5-7 | Final call, cart closes |
| Post-Launch | Days 8-14 | Thank buyers, follow up non-buyers |

## Multi-Agent Handoff
- **Triggers**: `landing-page` + `email-marketing` + `social-content` + `earned-media-outreach` (content agents, parallel)
- **After launch**: `sentiment-monitoring` (intelligence agent) monitors reception

## Related Skills
- `content-strategy` — sustain post-launch momentum
- `social-content` — adapt launch messaging for social
- `email-marketing` — email sequences for the launch
- `landing-page` — dedicated sales page
