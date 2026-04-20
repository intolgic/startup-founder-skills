---
name: interview-kit
description: When the user needs to design interview processes — questions, scorecards, take-home assignments, evaluation rubrics, and comp benchmarking.
agent: strategy
tools: [sequential-thinking, write_to_file, search_web]
related: [job-description, sourcing-outreach]
reads: [startup-context]
outputs: [deliverables/recruiting/interview-kit.md]
parallelizable: true
---

# Interview Kit

## When to Use
- Founder needs to design an interview process for a role
- Founder wants structured questions and evaluation rubrics
- Founder needs a take-home assignment or technical assessment
- Founder needs to calibrate comp against market

## Workflow
1. **Define the role requirements** — Key competencies, must-haves, culture-fit signals.
2. **Design the process** — Use `sequential-thinking` to structure interview stages.
3. **Write questions** — Behavioral, technical, and role-specific questions with rubrics.
4. **Create scorecards** — Consistent evaluation criteria across all interviewers.
5. **Benchmark comp** — Use `search_web` for current market rates.
6. **Deliver** — Save to `deliverables/recruiting/`.

## Antigravity Execution
### Process Design
Use `sequential-thinking` to design the interview pipeline:
1. Define core competencies to assess
2. Map each competency to an interview stage
3. Design questions that reveal each competency
4. Create scoring rubrics (1-5 scale with behavioral anchors)

### Comp Benchmarking
```
search_web("[role] compensation benchmark startup [stage] [location] 2025 2026")
search_web("[role] equity percentage early stage startup")
```

## Interview Process Structure
| Stage | Duration | Assessor | What to Evaluate |
|-------|----------|----------|------------------|
| Recruiter screen | 30 min | Founder/Recruiter | Fit, motivation, logistics |
| Technical/skill | 60 min | Hiring manager | Core competency |
| Take-home (optional) | 2-4 hours | Team | Applied skill, communication |
| Culture/values | 45 min | Team member | Values alignment, collaboration |
| Final/exec | 30 min | Founder | Vision alignment, closing |

## Scorecard Template
| Competency | 1 (Below) | 3 (Meets) | 5 (Exceeds) | Score |
|-----------|-----------|-----------|-------------|-------|
| [Competency] | [Behavioral anchor] | [Behavioral anchor] | [Behavioral anchor] | |

## Multi-Agent Handoff
- **Before**: `job-description` (content agent) defines the role
- **After**: `sourcing-outreach` (content agent) writes candidate outreach

## Related Skills
- `job-description` — write the job post
- `sourcing-outreach` — candidate outreach messages
