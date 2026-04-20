---
name: code-review
description: When the user asks for a code review, shares code for feedback, or says "review this", "check my code". Also activate for pull requests.
agent: engineering
tools: [view_file, grep_search, run_command, write_to_file]
related: [security-review, architecture-design]
reads: [startup-context]
outputs: [deliverables/engineering/code-review.md]
parallelizable: false
---

# Code Review

## When to Use
- User shares code (file, snippet, or diff) and asks for feedback
- Pre-merge quality gate or bug hunting
- Reviewing architectural decisions in a PR

## Workflow (Five-Step Methodology)
1. **Context** — Summarize PR purpose. Never start without understanding intent.
2. **Structure** — Evaluate architecture: right module/layer? Appropriate abstractions? Codebase pattern alignment?
3. **Details** — Correctness (logic errors, edge cases), Security (OWASP Top 10), Performance (N+1, O(n²)), Naming and clarity.
4. **Tests** — Behavioral assertions? Edge cases covered? Brittle or resilient?
5. **Feedback** — Prioritized, categorized report with code examples.

## Antigravity Execution
### Codebase Context
```
view_file("[file_path]")
grep_search(".", "[pattern_to_check]", includes=["*.ts", "*.py"])
run_command("npm test") or run_command("pytest")
run_command("npx eslint [file]") or run_command("ruff check [file]")
```

### OWASP Quick Checks
Use `grep_search` for common vulnerability patterns:
```
grep_search(".", "dangerouslySetInnerHTML|v-html", includes=["*.tsx", "*.vue"])
grep_search(".", "exec(|eval(|system(", includes=["*.py", "*.js"])
grep_search(".", "password|secret|api_key", includes=["*.env", "*.config.*"])
```

## Severity Definitions
| Severity | Definition | Action |
|----------|-----------|--------|
| Critical | Security vuln, data loss, crash | Block merge |
| Major | Significant bug, perf regression | Should fix |
| Minor | Style, naming, minor optimization | Fix when convenient |
| Positive | Well-written code, good patterns | Acknowledge |

## Review Principles
- Ground feedback in specifics — file, line, concrete improvement
- Recognize good work explicitly
- Acknowledge author reasoning before proposing alternatives
- Don't block on style when linting handles it
- Treat test review with equal weight

## Multi-Agent Handoff
- **When critical security findings**: Chain to `security-review` for deep audit
- **When structural problems**: Chain to `architecture-design` for rethinking

## Related Skills
- `security-review` — deep-dive security audit
- `architecture-design` — when code review reveals structural problems
