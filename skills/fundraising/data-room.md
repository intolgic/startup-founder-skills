---
name: data-room
description: When the user wants to prepare a due diligence data room for fundraising, or when an investor has requested additional materials after a pitch. Also activates for "data room", "due diligence", "DD checklist".
agent: content
tools: [view_file, list_dir, write_to_file, search_web]
related: [pitch-deck, investor-research]
reads: [startup-context]
outputs: [deliverables/fundraising/data-room-checklist.md]
parallelizable: true
---

# Data Room

## When to Use
- The founder is mid-fundraise and investors are requesting due diligence materials.
- The founder wants to proactively prepare a data room before starting outreach.
- The founder received a term sheet and needs to prepare for confirmatory due diligence.

## Context Required
From `startup-context`: stage, legal entity type, founding date, team composition, fundraising history, cap table basics, revenue/metrics, and any existing legal or financial documents.

## Workflow
1. **Read startup context** — Pull company details from `.antigravity/context/startup-context.md`.
2. **Assess the DD stage** — Proactive prep, initial DD, or confirmatory DD.
3. **Audit existing files** — Use `list_dir` and `view_file` to scan the workspace for existing documents.
4. **Generate the checklist** — Produce a stage-appropriate checklist. Mark each item as: Exists, Needs Update, Needs Creation, or Not Applicable.
5. **Draft missing items** — Use `write_to_file` for templates the founder needs.
6. **Organize the room** — Recommend a folder structure and access controls.

## Antigravity Execution
### Workspace Audit
Use `list_dir` to scan for existing docs. Use `grep_search` to find certificates, cap tables, and financial documents in the workspace.

### Template Generation
For missing documents, generate templates with `write_to_file` to `deliverables/fundraising/data-room/`.

## Frameworks & Best Practices

### Master Due Diligence Checklist
**1. Corporate Documents**: Certificate of Incorporation, bylaws, board minutes, board consent, stockholder agreements, QSBS eligibility, state registrations, pending litigation.

**2. Cap Table & Equity**: Fully diluted cap table, option plan, SAFEs/convertible notes, pro forma post-round, 409A valuation (<12 months old).

**3. Financials**: P&L, balance sheet, cash flow (last 12 months monthly). Bank balance, burn rate. 18-36 month projections. Unit economics.

**4. Metrics & KPIs**: Monthly KPI dashboard, cohort retention, sales pipeline or funnel conversion.

**5. Product & Technology**: Product roadmap, architecture overview, IP ownership, open source license audit.

**6. Contracts & Customers**: Top 10 customer contracts, customer concentration analysis, key vendor agreements.

**7. Team & HR**: Org chart, employment agreements (IP assignment), contractor agreements, option grants.

**8. Legal & Compliance**: Privacy policy, GDPR/CCPA status, trademarks, terms of service, insurance.

### Stage-Specific Scoping
- **Pre-seed / Seed**: Focus on sections 1, 2, 3 (lighter), and 7.
- **Series A**: All sections. Monthly financials 12+ months. Current 409A required.
- **Post-term sheet DD**: Everything plus lead investor's counsel requests.

### Red Flags That Kill Deals
- Cap table inconsistencies
- Missing IP assignment agreements for contractors
- Stale or missing 409A
- Financial statements that don't reconcile

## Multi-Agent Handoff
- **Runs in parallel with**: `investor-research` (research agent)
- **Before this skill**: `pitch-deck` content drives what investors will ask for

## Related Skills
- `pitch-deck` — the deck is the top-of-funnel; the data room is supporting evidence
- `investor-research` — knowing which investors are in pipeline helps prioritize preparation
