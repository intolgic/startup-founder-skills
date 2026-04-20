---
name: privacy-policy
description: When the user needs to draft, review, or update a privacy policy for their product.
agent: compliance
tools: [search_web, write_to_file, sequential-thinking]
related: [terms-of-service, soc2-prep]
reads: [startup-context]
outputs: [deliverables/legal/privacy-policy.md]
parallelizable: true
---

# Privacy Policy

## When to Use
- Launching a product that collects user data
- Expanding to new jurisdictions (EU/GDPR, California/CCPA)
- Updating policy for new data collection practices

## Workflow
1. **Assess data practices** — What data you collect, how you use it, who you share it with.
2. **Determine jurisdictions** — Use `search_web` for latest GDPR, CCPA, and other privacy law requirements.
3. **Draft the policy** — Cover all required sections for applicable jurisdictions.
4. **Flag risks** — Use `sequential-thinking` for compliance gap analysis.
5. **Deliver** — Save to `deliverables/legal/`. Include disclaimer.

## Antigravity Execution
```
search_web("GDPR privacy policy requirements 2025 2026 changes")
search_web("CCPA CPRA privacy policy requirements latest")
search_web("[industry] specific privacy regulations")
```

## Required Sections
1. What data you collect and why
2. Legal basis for processing (GDPR)
3. How data is used
4. Third-party sharing and sub-processors
5. Data retention periods
6. User rights (access, deletion, portability)
7. Cookie policy
8. Children's data (if applicable)
9. International data transfers
10. Contact information and DPO

**Disclaimer:** Not a substitute for legal counsel.

## Multi-Agent Handoff
- **Parallel with**: `terms-of-service`, `soc2-prep` (all compliance docs can be generated simultaneously)

## Related Skills
- `terms-of-service` — often updated together
- `soc2-prep` — privacy practices are part of SOC 2
