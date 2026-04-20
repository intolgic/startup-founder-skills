---
name: process-docs
description: When the user needs to create SOPs, playbooks, runbooks, or other operational documentation.
agent: content
tools: [write_to_file, view_file]
related: [support-docs, board-update]
reads: [startup-context]
outputs: [deliverables/operations/process-doc.md]
parallelizable: true
---

# Process Docs

## When to Use
- Founder needs to document a recurring process
- Founder needs SOPs for team onboarding
- Founder needs runbooks for incident response or deployment

## Workflow
1. **Identify the process** — What process, who executes it, how often.
2. **Observe or interview** — Read existing docs with `view_file` if any exist.
3. **Document step-by-step** — Numbered steps with decision points, error handling, and escalation paths.
4. **Add context** — When to use, who owns it, how to update it.
5. **Deliver** — Save to `deliverables/operations/`.

## SOP Structure
1. **Purpose** — Why this process exists
2. **Scope** — When to use, when NOT to use
3. **Owner** — Who maintains this doc
4. **Prerequisites** — What's needed before starting
5. **Steps** — Numbered, with decision trees where applicable
6. **Troubleshooting** — Common issues and fixes
7. **Review schedule** — How often to update

## Related Skills
- `support-docs` — customer-facing documentation
- `board-update` — operational reporting
