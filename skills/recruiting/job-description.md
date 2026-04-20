---
name: job-description
description: When the user needs to write a compelling job description that attracts top candidates.
agent: content
tools: [write_to_file, search_web]
related: [interview-kit, sourcing-outreach, employer-brand]
reads: [startup-context]
outputs: [deliverables/recruiting/job-description.md]
parallelizable: true
---

# Job Description

## When to Use
- Founder needs to write a job post for any role
- Founder wants to refresh an existing job description that isn't attracting candidates

## Workflow
1. **Read startup context** — Understand company stage, culture, tech stack, team size.
2. **Research comp benchmarks** — Use `search_web` for current salary ranges for the role and level.
3. **Draft the JD** — Follow the structure below. Avoid corporate jargon.
4. **Optimize for search** — Include keywords candidates actually search for.
5. **Deliver** — Save to `deliverables/recruiting/`.

## Antigravity Execution
### Comp Research
```
search_web("[role title] salary range [location] 2025 2026 startup")
search_web("[role title] job description best practices startup")
```

## JD Structure
1. **Hook** (2-3 sentences) — What makes this role exciting. Lead with impact, not requirements.
2. **About Us** — Company one-liner, stage, mission, traction. Keep brief.
3. **The Role** — What they'll do day-to-day. Be specific about projects and responsibilities.
4. **You** — Skills and experience needed. Separate must-haves from nice-to-haves. Max 5 must-haves.
5. **What We Offer** — Comp range, equity, benefits, growth opportunities. Be transparent on salary.
6. **How to Apply** — Clear next step. Remove friction.

## Principles
- Write for the person you want to hire, not HR compliance
- Specific > generic: "Build our real-time data pipeline" > "Work on exciting projects"
- Keep must-haves to 5 or fewer — long lists deter qualified candidates
- Include salary range — postings with ranges get 2x more applicants
- Avoid "rockstar", "ninja", "10x" — they repel experienced candidates

## Multi-Agent Handoff
- **After**: `sourcing-outreach` (content agent) writes recruiting messages for this role
- **After**: `interview-kit` (strategy agent) designs the interview process

## Related Skills
- `interview-kit` — design the interview process
- `sourcing-outreach` — write candidate outreach
- `employer-brand` — careers page and culture content
