---
name: mvp-scoping
description: When the user needs to decide what to build, cut, and defer for a first release or minimum viable version.
agent: strategy
tools: [sequential-thinking, write_to_file]
related: [prd-writing, roadmap-planning]
reads: [startup-context]
outputs: [deliverables/product/mvp-scope.md]
parallelizable: false
---

# MVP Scoping

## When to Use
Activate when a founder has an idea or full feature spec and needs to distill it to the smallest version worth building. Trigger phrases: "what's our MVP", "what should we cut", "scope this down", "what do we build first."

## Workflow
1. **State the hypothesis** — "We believe [users] will [behavior] if we provide [capability], and we'll know when [measurable signal]."
2. **List all candidate features** — Enumerate every feature from the full vision.
3. **Apply MoSCoW** — Use `sequential-thinking` to classify each as Must/Should/Could/Won't Have.
4. **Identify risks** — For each Must Have, flag technical, market, and execution risks.
5. **Define the cut line** — Everything above ships in v1. Everything below has a trigger for when it gets built.
6. **Estimate and validate** — If Must Haves exceed timeline by 20%+, force-rank and demote the lowest.
7. **Write the MVP spec** — Save to `deliverables/product/`.

## Antigravity Execution
### MoSCoW Analysis
Use `sequential-thinking` with 6+ thoughts to rigorously classify each feature. For each Must Have, ask: "If we remove this, does the product still test the hypothesis?"

## MoSCoW Rules
- **Must Have** (<40% of features): Product doesn't work without it. Apply ruthlessly.
- **Should Have**: Important but product launches without it. Users notice the gap.
- **Could Have**: Nice-to-have. Zero impact on Must Haves.
- **Won't Have**: Explicitly out of scope. Prevents scope creep.

## Key Principles
- **Cupcake, not cake layer** — A complete small experience, not an incomplete large one
- **Optimize for learning speed** — MVP tests a hypothesis as fast as possible
- **Manual before automated** — If it works manually for 50 users, don't automate in MVP
- **One user segment** — Pick the segment with strongest pain and shortest sales cycle
- **Risk-first sequencing** — Build the riskiest Must Have first
- **Scope creep signals**: "while we're at it", "it would be easy to also", "users will expect"

## Multi-Agent Handoff
- **After**: `prd-writing` (content agent) writes a PRD for the Must Have set
- **After**: `roadmap-planning` (strategy agent) places Should/Could items into roadmap

## Related Skills
- `prd-writing` — write PRD for the scoped MVP
- `roadmap-planning` — place deferred items in the roadmap
- `user-research-synthesis` — validate which features are truly Must Have
