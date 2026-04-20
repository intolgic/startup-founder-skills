---
name: fundraising-sprint
description: "Help me prepare to raise" — Full fundraising preparation orchestrating 5 skills across 3 agents.
trigger: ["help me raise", "prepare to fundraise", "fundraising prep", "ready to raise"]
skills: [investor-research, pitch-deck, data-room, fundraising-email, accelerator-application]
agents: [research, strategy, content]
---

# Fundraising Sprint Workflow

## Overview
A compound workflow that takes a founder from "I want to raise money" to a complete fundraising package: investor list, pitch deck, data room, and outreach emails.

## Execution Flow

```mermaid
graph LR
    A[Research Agent<br/>investor-research] --> C[Content Agent<br/>pitch-deck]
    A --> D[Content Agent<br/>fundraising-email]
    B[Content Agent<br/>data-room] --> E[Final Package]
    C --> E
    D --> E
```

## Phase 1: Parallel Research + Data Room Audit (Simultaneous)

### Track A: Research Agent — `investor-research`
- Run parallel `search_web` calls for VCs matching stage/sector/geography
- Score and tier the investor list using the 7-Point Filter
- Save to `deliverables/fundraising/investor-list.md`

### Track B: Content Agent — `data-room`
- `list_dir` and `grep_search` to audit existing documents
- Generate the stage-appropriate DD checklist
- Create templates for missing documents
- Save to `deliverables/fundraising/data-room-checklist.md`

**These two tracks run in parallel** — no dependency between them.

## Phase 2: Sequential — Pitch Deck (After investor research)

### Content Agent — `pitch-deck`
- Read the investor list to understand what investors care about
- Use `search_web` for current market data
- Draft all 10-12 slides with narrative arc
- Use `generate_image` for visual assets
- Save to `deliverables/fundraising/pitch-deck.md`

## Phase 3: Sequential — Outreach Emails (After deck + investor list)

### Content Agent — `fundraising-email`
- For each Tier 1 investor, draft a personalized cold outreach email
- Use investor-specific research to personalize each email
- Include the deck narrative as the email hook
- Save to `deliverables/fundraising/outreach-emails.md`

## Output Package
```
deliverables/fundraising/
├── investor-list.md           # Tiered, scored investor list
├── pitch-deck.md              # Slide-by-slide deck content
├── data-room-checklist.md     # DD checklist with status
├── data-room/                 # Templates for missing docs
└── outreach-emails.md         # Personalized investor emails
```

## Example Trigger
"Help me prepare to raise a $3M seed round for our developer tools startup."
