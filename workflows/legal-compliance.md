---
name: legal-compliance
description: "Get our legal house in order" — Generate all compliance docs in parallel.
trigger: ["legal house in order", "compliance docs", "all legal documents", "compliance package"]
skills: [privacy-policy, terms-of-service, soc2-prep, contract-review]
agents: [compliance]
---

# Legal Compliance Workflow

## Execution Flow

```mermaid
graph LR
    A[Compliance Agent<br/>privacy-policy] --> D[Complete Legal Package]
    B[Compliance Agent<br/>terms-of-service] --> D
    C[Compliance Agent<br/>soc2-prep] --> D
```

## Phase 1: All Compliance Docs (Fully Parallel)
All three skills run simultaneously — no dependencies between them:
- **privacy-policy**: Draft privacy policy for all applicable jurisdictions
- **terms-of-service**: Draft ToS for the product
- **soc2-prep**: SOC 2 readiness assessment and policy templates

## Phase 2: Review (Optional, Sequential)
- **contract-review**: Review any existing contracts against the new compliance framework

## Output Package
```
deliverables/legal/
├── privacy-policy.md
├── terms-of-service.md
├── soc2-prep.md
└── contract-review.md (if applicable)
```

**All documents include**: "Not a substitute for legal counsel."
