---
name: terms-of-service
description: When the user needs to draft, review, or update terms of service for their SaaS product or web application.
agent: compliance
tools: [search_web, write_to_file, sequential-thinking]
related: [privacy-policy, contract-review]
reads: [startup-context]
outputs: [deliverables/legal/terms-of-service.md]
parallelizable: true
---

# Terms of Service

## When to Use
- Launching a SaaS product or web application
- Updating terms for new features, pricing, or policies
- Preparing for enterprise customers who review ToS

## Workflow
1. **Assess product type** — SaaS, marketplace, API, consumer app.
2. **Research requirements** — Use `search_web` for jurisdiction-specific requirements and industry standards.
3. **Draft the ToS** — Cover all required sections.
4. **Review for risks** — Use `sequential-thinking` for clause-by-clause risk assessment.
5. **Deliver** — Save to `deliverables/legal/`. Include disclaimer.

## Antigravity Execution
```
search_web("SaaS terms of service best practices 2025")
search_web("[jurisdiction] terms of service legal requirements")
```

## Required Sections
1. Acceptance of terms
2. Service description and scope
3. User accounts and responsibilities
4. Acceptable use policy
5. Intellectual property
6. Payment and billing (if applicable)
7. Service level commitments
8. Limitation of liability
9. Indemnification
10. Termination
11. Dispute resolution
12. Governing law
13. Modifications to terms

**Disclaimer:** Not a substitute for legal counsel.

## Multi-Agent Handoff
- **Parallel with**: `privacy-policy`, `soc2-prep`

## Related Skills
- `privacy-policy` — often updated together
- `contract-review` — reviewing customer contracts
