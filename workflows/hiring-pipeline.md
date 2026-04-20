---
name: hiring-pipeline
description: "Help me hire a [role]" — Full recruiting workflow from JD to interview kit.
trigger: ["help me hire", "recruit a", "we need to hire", "hiring pipeline"]
skills: [job-description, interview-kit, sourcing-outreach, employer-brand]
agents: [research, strategy, content]
---

# Hiring Pipeline Workflow

## Execution Flow

```mermaid
graph LR
    A[Research<br/>comp benchmarking] --> B[Content Agent<br/>job-description]
    A --> C[Strategy Agent<br/>interview-kit]
    B --> D[Content Agent<br/>sourcing-outreach]
    C --> D
    B --> E[Content Agent<br/>employer-brand]
    D --> F[Complete Hiring Package]
    E --> F
```

## Phase 1: Research + JD + Interview Kit (Parallel)
- Comp benchmarking via `search_web`
- **job-description**: Write the JD
- **interview-kit**: Design the interview process and scorecards

## Phase 2: Outreach + Brand (Parallel, after JD)
- **sourcing-outreach**: Write candidate messages
- **employer-brand**: Careers page content

## Output Package
```
deliverables/recruiting/
├── job-description.md
├── interview-kit.md
├── sourcing-outreach.md
└── employer-brand.md
```
