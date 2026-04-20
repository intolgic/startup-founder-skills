---
name: email-marketing
description: When the user needs to design, write, or optimize email sequences.
agent: content
tools: [write_to_file, search_web]
related: [cold-outreach, content-strategy, onboarding-flow]
reads: [startup-context]
outputs: [deliverables/marketing/email-campaign.md]
parallelizable: true
---

# Email Marketing

## When to Use
- Welcome series for new signups
- Nurture campaigns for leads
- Re-engagement flows for inactive users
- Newsletter strategy
- Product announcement emails

## Workflow
1. **Define the sequence goal** — What action should recipients take.
2. **Map the journey** — What emails, in what order, with what triggers.
3. **Write each email** — Subject line, preview text, body, CTA.
4. **Set timing and triggers** — Days between emails, behavioral triggers.
5. **Deliver** — Save to `deliverables/marketing/`.

## Antigravity Execution
```
search_web("[industry] email marketing benchmarks open rate click rate 2025")
search_web("welcome email sequence best practices SaaS")
```

## Email Sequence Types
- **Welcome** (3-5 emails): Introduce → activate → value demo → social proof → upgrade
- **Nurture** (5-7 emails): Educate → case study → comparison → demo offer → urgency
- **Re-engagement** (3 emails): "We miss you" → value reminder → last chance
- **Newsletter**: Weekly/biweekly, consistent format, 80% value / 20% promotion

## Email Principles
- Subject lines: 6-10 words, create curiosity or state benefit
- Preview text: Complement (not repeat) the subject line
- Body: One idea per email, one CTA
- Mobile-first: 50%+ open on mobile
- Send time: Test, but Tuesday-Thursday 9-11am is a good start

## Related Skills
- `cold-outreach` — prospecting emails (different from marketing emails)
- `content-strategy` — email as a content distribution channel
- `onboarding-flow` — welcome emails are part of onboarding
