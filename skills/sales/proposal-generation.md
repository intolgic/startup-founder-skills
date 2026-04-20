---
name: proposal-generation
description: When a founder needs to create a sales proposal, SOW, contract, NDA, or MSA. Activate when the user mentions proposal, SOW, quote, contract, NDA, MSA.
agent: content
tools: [write_to_file, search_web, view_file]
related: [sales-script, cold-outreach]
reads: [startup-context]
outputs: [deliverables/sales/proposal.md]
parallelizable: true
---

# Proposal Generation

## When to Use
- Starting a new client engagement needing a contract or proposal
- Client asks for a proposal with pricing and timeline
- Partnership or vendor relationship requiring an MSA
- Need an NDA or Statement of Work

## Workflow
1. **Gather requirements** — Document type, jurisdiction, engagement type, parties, scope, financial terms, timeline, special requirements.
2. **Select document type** — Fixed-price contract, consulting retainer, SaaS partnership, NDA, SOW, or full proposal.
3. **Apply jurisdiction rules** — US (work-for-hire), EU (explicit IP assignment), DACH (Nutzungsrechte transfer).
4. **Draft the document** — Use `write_to_file` with bracketed placeholders for client-specific data.
5. **Add GDPR addendum if needed** — For EU/DACH engagements.
6. **Review for pitfalls** — Missing IP assignment, vague acceptance criteria, no change order process.

## Antigravity Execution
### Jurisdiction Research
```
search_web("[jurisdiction] contract law requirements 2025 SaaS")
search_web("GDPR data processing addendum template requirements")
```

### Document Generation
```
write_to_file("deliverables/sales/proposal-[client]-[date].md", document)
```

## Key Clauses Reference
| Clause | Options |
|--------|---------|
| Payment | Net-30, milestone-based, monthly retainer |
| IP ownership | Work-for-hire (US), assignment (EU/UK), Nutzungsrechte (DACH) |
| Liability cap | 1x contract value (standard), 3x (high-risk) |
| Termination | For cause (14-day cure), convenience (30/60/90-day) |
| Confidentiality | 2-5 year term, perpetual for trade secrets |
| Dispute resolution | AAA (US), ICC (EU), LCIA (UK), DIS (DACH) |

## Pricing Presentation
Present three tiers to anchor the prospect:
| | Starter | Recommended | Premium |
|---|---------|-------------|---------|
| Scope | Core deliverables | Core + integrations | Everything + custom |
| Price | $X | $Y | $Z |

**Disclaimer:** Not a substitute for legal counsel.

## Multi-Agent Handoff
- **Before**: `sales-script` for the sales conversations that precede the proposal
- **After**: `contract-review` (compliance agent) for final legal review

## Related Skills
- `sales-script` — sales conversations that lead to proposals
- `cold-outreach` — initial conversations that lead to proposal-stage deals
