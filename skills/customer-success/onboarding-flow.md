---
name: onboarding-flow
description: When the user needs to design, improve, or audit a post-signup activation flow.
agent: strategy
tools: [sequential-thinking, write_to_file, search_web]
related: [support-docs, email-marketing, churn-analysis]
reads: [startup-context]
outputs: [deliverables/customer-success/onboarding-flow.md]
parallelizable: true
---

# Onboarding Flow

## When to Use
- Designing a new user onboarding experience
- Activation rate is lagging
- Time-to-value feels excessive

## Workflow
1. **Define the aha moment** — What action signals the user has found value.
2. **Map current flow** — Use `sequential-thinking` to diagram every step from signup to activation.
3. **Identify drop-off points** — Where users abandon. Research with `search_web` for benchmarks.
4. **Redesign the flow** — Minimize steps to aha moment. Produce mermaid flow diagram.
5. **Design supporting emails** — Welcome sequence that guides users to activation.
6. **Deliver** — Save to `deliverables/customer-success/`.

## Key Principles
- Minimize steps between signup and first value
- Progressive disclosure — don't ask for everything upfront
- Show don't tell — let users experience the product immediately
- Measure activation rate, not just signups

## Related Skills
- `support-docs` — documentation that supports onboarding
- `email-marketing` — welcome email sequences
- `churn-analysis` — understand why users don't activate
