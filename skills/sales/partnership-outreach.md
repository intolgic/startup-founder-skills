---
name: partnership-outreach
description: When a founder needs to write partnership or BD emails, craft integration pitches, or create co-marketing proposals. Activate for partnerships, business development, integration proposals, co-marketing.
agent: content
tools: [search_web, write_to_file, browser_subagent]
related: [cold-outreach, proposal-generation]
reads: [startup-context]
outputs: [deliverables/sales/partnership-outreach.md]
parallelizable: true
---

# Partnership Outreach

## When to Use
Activate when a founder needs to identify and reach out to potential partners, write partnership emails, propose integrations, or create co-marketing proposals.

## Workflow
1. **Gather context** — Read startup-context. Understand product, traction, and partnership goals.
2. **Identify partner fit** — Use the Partner Evaluation Framework (score 1-5 on: audience overlap, complementary value, stage alignment, distribution leverage, strategic timing).
3. **Research the partner** — Use `search_web` to find partner company intel, recent announcements, and the right contact.
4. **Map the win-win** — Define what each side gets. If you can't articulate both sides, the proposal will fail.
5. **Draft outreach** — Structure: Shared Audience → Mutual Benefit → Proof → Lightweight Ask.
6. **Prepare the proposal** — If initial outreach gets a response, draft a 1-2 page partnership proposal.

## Antigravity Execution
### Partner Research
```
search_web("[partner company] partnerships integrations partner program 2025")
search_web("[partner company] API documentation developer ecosystem")
browser_subagent("Navigate to [partner company] partner/integration page, extract program details and requirements")
```

## Partnership Types
| Type | Best For | Typical Structure |
|------|----------|-------------------|
| Integration | Complementary SaaS tools | Joint engineering, shared docs, marketplace listing |
| Co-marketing | Overlapping audiences | Shared leads, co-branded content |
| Referral | Adjacent spaces | Referral fees or reciprocal intros |
| Reseller/Channel | Agencies, consultants | Revenue share, tiered pricing |
| Strategic alliance | Highly aligned vision | Joint roadmap, executive sponsorship |

## Email Principles
- Lead with what you bring, not what you want
- Be specific: "30% of our 2,000 customers also use your product" > "We should partner"
- Quantify the opportunity
- Keep initial email to 100-150 words
- Goal is a 20-minute call, not a signed agreement

## Follow-Up Sequence
| Touch | Timing | Angle |
|-------|--------|-------|
| 1 | Day 0 | Primary partnership pitch |
| 2 | Day 5 | Specific data point reinforcing the opportunity |
| 3 | Day 12 | Market trend or competitor partnership creating urgency |
| 4 | Day 20 | Brief breakup: "Should I circle back next quarter?" |

## Multi-Agent Handoff
- **Research phase** (research agent): Partner company intel gathering
- **Content phase** (content agent): Email drafting and proposal creation
- **After**: `proposal-generation` for formal partnership agreement

## Related Skills
- `cold-outreach` — underlying outreach mechanics
- `proposal-generation` — when partnership advances to formal proposal
