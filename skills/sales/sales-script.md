---
name: sales-script
description: When a founder needs demo scripts, discovery call frameworks, objection handling, RFP responses, competitive matrices, POC planning, or closing playbooks.
agent: content
tools: [write_to_file, search_web, sequential-thinking]
related: [cold-outreach, proposal-generation]
reads: [startup-context]
outputs: [deliverables/sales/sales-script.md]
parallelizable: true
---

# Sales Script

## When to Use
- Preparing for a discovery call, product demo, or closing meeting
- Responding to an RFP/RFI
- Building a competitive feature comparison matrix
- Planning a proof-of-concept (POC)
- Handling objections or conducting win/loss analysis

## Workflow
1. **Gather context** — Read startup-context. Identify script type needed.
2. **Map customer requirements** — Document prospect's architecture, pain points, integration needs.
3. **Assess competitive landscape** — Use `search_web` to research competitors in the deal.
4. **Score requirement coverage** — For RFPs: Full (100%), Partial (50%), Planned (25%), Gap (0%).
5. **Map pain to value** — Connect each pain point to a specific capability with proof.
6. **Draft the script** — Use `sequential-thinking` for objection handling trees.
7. **Prepare objection handling** — LAER model: Listen, Acknowledge, Explore, Respond.

## Antigravity Execution
### Competitive Research
```
search_web("[competitor] features pricing comparison 2025")
search_web("[competitor] vs [our product] reviews")
```

### Objection Tree Building
Use `sequential-thinking` to map objection categories → concerns → responses → proof points.

## Discovery Call Framework (30 min)
| Phase | Duration | What to Do |
|-------|----------|------------|
| Rapport & agenda | 3 min | Set agenda, confirm time |
| Situation questions | 7 min | Current state and workflow |
| Problem questions | 8 min | Pain points, frequency, impact |
| Implication questions | 5 min | Cost of not solving |
| Need-payoff questions | 4 min | Let them articulate value |
| Next steps | 3 min | Summarize, schedule demo |

## Demo Script Structure
| Segment | Duration | Content |
|---------|----------|---------|
| Opening | 5 min | Thank, recap discovery, set agenda |
| Use Case 1 | 7 min | Primary pain point demo |
| Check-in | 2 min | "How does this compare?" |
| Use Case 2 | 7 min | Secondary pain point |
| Use Case 3 | 6 min | Differentiator or delight feature |
| Integration | 10 min | Connector setup, data flow |
| Admin & security | 5 min | RBAC, audit logs, SSO |
| Q&A | 5 min | Live questions |
| Close | 5 min | Summarize value, propose next steps |

## Objection Handling (LAER Model)
| Category | Example | Response Strategy |
|----------|---------|-------------------|
| Price | "Too expensive" | Reframe as ROI |
| Timing | "Not the right time" | Uncover real blocker |
| Competition | "We use X already" | Differentiate on their specific pain |
| Authority | "Need to check with boss" | Enable the champion |
| Status quo | "What we have works" | Quantify hidden cost |
| Trust | "You are too small" | Lead with proof |

## RFP Bid/No-Bid Framework
- **Bid:** Coverage >70% AND must-have gaps <=3
- **Conditional Bid:** Coverage 50-70% OR must-have gaps 2-3
- **No-Bid:** Coverage <50% OR must-have gaps >3

## Multi-Agent Handoff
- **Before**: `cold-outreach` (content agent) generates the meetings
- **After**: `proposal-generation` (content agent) creates the formal proposal

## Related Skills
- `cold-outreach` — generates meetings that lead to sales conversations
- `proposal-generation` — formal proposal after successful demo
