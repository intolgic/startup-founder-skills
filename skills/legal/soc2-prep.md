---
name: soc2-prep
description: When the user needs to prepare for SOC 2 compliance — policy templates, control mapping, and evidence collection.
agent: compliance
tools: [search_web, write_to_file, sequential-thinking, run_command]
related: [privacy-policy, security-review]
reads: [startup-context]
outputs: [deliverables/legal/soc2-prep.md]
parallelizable: true
---

# SOC 2 Prep

## When to Use
- Enterprise customer requires SOC 2 certification
- Founder wants to start SOC 2 preparation
- Security posture assessment needed

## Workflow
1. **Assess current state** — Use `run_command` for security scans. Review existing policies.
2. **Research requirements** — Use `search_web` for current SOC 2 Trust Service Criteria.
3. **Map controls** — Use `sequential-thinking` to map existing practices to SOC 2 criteria.
4. **Generate policy templates** — Use `write_to_file` for missing policies.
5. **Create evidence collection checklist** — What to gather for the audit.
6. **Build remediation roadmap** — Prioritize gaps by risk and effort.

## Antigravity Execution
```
search_web("SOC 2 Type II requirements 2025 2026 startup guide")
search_web("SOC 2 policy templates information security")
run_command("npm audit") or equivalent dependency scan
```

## SOC 2 Trust Service Criteria
1. **Security** (Common Criteria) — Required for all SOC 2 reports
2. **Availability** — System uptime and disaster recovery
3. **Processing Integrity** — Data processing accuracy
4. **Confidentiality** — Data protection and access controls
5. **Privacy** — Personal information handling

## Key Policies Needed
- Information Security Policy
- Access Control Policy
- Change Management Policy
- Incident Response Plan
- Risk Assessment Process
- Vendor Management Policy
- Data Classification Policy
- Business Continuity Plan

## Timeline Estimate
| Phase | Duration |
|-------|----------|
| Gap assessment | 2-4 weeks |
| Policy creation | 4-8 weeks |
| Control implementation | 8-16 weeks |
| Evidence collection | 4-8 weeks |
| Type I audit | 4-6 weeks |
| Observation period (Type II) | 6-12 months |

## Multi-Agent Handoff
- **Before**: `security-review` (engineering agent) for technical security assessment
- **Parallel with**: `privacy-policy`, `terms-of-service`

## Related Skills
- `privacy-policy` — privacy practices are part of SOC 2
- `security-review` — technical security assessment
