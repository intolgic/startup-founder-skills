---
name: contract-review
description: When the user needs to review an existing contract, assess risk, or evaluate terms before signing.
agent: compliance
tools: [view_file, sequential-thinking, write_to_file, search_web]
related: [terms-of-service, privacy-policy]
reads: [startup-context]
outputs: [deliverables/legal/contract-review.md]
parallelizable: false
---

# Contract Review

## When to Use
- Reviewing a vendor, partner, or customer contract before signing
- Assessing risk in proposed terms
- Comparing contract terms against market standards

## Workflow
1. **Read the contract** — Use `view_file` to read the document.
2. **Systematic review** — Use `sequential-thinking` to check each clause against the risk framework.
3. **Research standards** — Use `search_web` for market-standard terms for comparison.
4. **Flag risks** — Categorize by severity (Critical/Major/Minor).
5. **Provide rewrites** — Specific clause rewrites, not just "this is risky."
6. **Deliver** — Save review report to `deliverables/legal/`.

## Antigravity Execution
```
view_file("[contract_path]")
search_web("[contract type] standard terms market benchmarks")
```

Use `sequential-thinking` to systematically check:
1. IP assignment and ownership
2. Liability caps and indemnification
3. Termination and exit clauses
4. Payment terms and penalties
5. Non-compete and exclusivity
6. Data handling and privacy
7. Governing law and dispute resolution

## Risk Categories
| Severity | Definition |
|----------|-----------|
| Critical | Could cause significant financial loss or legal liability |
| Major | Unfavorable terms that should be negotiated |
| Minor | Non-standard but acceptable with awareness |

**Disclaimer:** Not a substitute for legal counsel. Lawyer signs off.

## Multi-Agent Handoff
- **Before**: `proposal-generation` (content agent) when you need to counter-propose

## Related Skills
- `terms-of-service` — your own terms
- `privacy-policy` — data handling clauses
