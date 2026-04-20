---
name: architecture-design
description: When the user needs to design or evaluate system architecture — service boundaries, data models, API contracts, infrastructure topology, or dependency analysis.
agent: engineering
tools: [view_file, grep_search, list_dir, run_command, write_to_file, mcp_context7]
related: [tech-stack-eval, security-review, code-review]
reads: [startup-context]
outputs: [deliverables/engineering/architecture.md]
parallelizable: false
---

# Architecture Design

## When to Use
- Starting a new product or major feature that needs system design
- Choosing between monolith, modular monolith, microservices
- Selecting a database, designing data models or API contracts
- Writing Architecture Decision Records (ADRs)

## Workflow
1. **Gather requirements** — Functional, non-functional (latency, throughput, availability), and constraints.
2. **Assess existing codebase** — Use `list_dir`, `view_file`, `grep_search` to detect current patterns.
3. **Analyze dependencies** — Use `run_command` for dependency audits (npm, pip, cargo).
4. **Select architecture pattern** — Use decision matrix below. Default: modular monolith for teams <10.
5. **Select database** — Match data characteristics to the right technology.
6. **Design data model** — Produce mermaid ER diagram.
7. **Define API contracts** — Key endpoints with method, path, request/response shapes.
8. **Generate architecture diagram** — Mermaid C4 or flowchart.
9. **Write ADRs** — Status/Context/Decision/Consequences/Alternatives.
10. **Identify risks** — Single points of failure, scaling bottlenecks.

## Antigravity Execution
### Codebase Analysis
```
list_dir(".")
list_dir("src/")
grep_search(".", "import|require|from", includes=["*.ts", "*.py", "*.go"])
view_file("package.json") or view_file("requirements.txt")
run_command("npm ls --depth=0") or run_command("pip list")
```

### Framework Documentation
```
mcp_context7("Next.js app router architecture best practices")
mcp_context7("PostgreSQL schema design patterns")
```

## Architecture Pattern Selection
| Team Size | Recommended |
|-----------|------------|
| 1-3 | Modular monolith |
| 4-10 | Modular monolith or service-oriented |
| 10+ | Consider microservices |

## Key Design Principles
- Every entity has a clear owner (one module writes, others read via API)
- Version APIs from day one (`/v1/resource`)
- Consistent error shapes: `{ "error": { "code": "...", "message": "..." } }`
- Design write operations for idempotency
- Avoid distributed transactions — use sagas or eventual consistency

## ADR Format
**Status** (Proposed/Accepted/Deprecated) | **Context** (what prompted it) | **Decision** (what and why) | **Consequences** (trade-offs) | **Alternatives** (what else was evaluated)

## Multi-Agent Handoff
- **After**: `tech-stack-eval` (engineering agent) for specific technology selection
- **After**: `security-review` (engineering agent) to review architecture for threats
- **After**: `code-review` (engineering agent) to verify implementation matches design

## Related Skills
- `tech-stack-eval` — choose specific technologies
- `security-review` — review for threat vectors
- `code-review` — verify code matches architectural intent
