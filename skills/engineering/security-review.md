---
name: security-review
description: When the user needs a security assessment — threat modeling, vulnerability review, auth flow audit, dependency scanning.
agent: engineering
tools: [run_command, grep_search, view_file, search_web, write_to_file]
related: [code-review, architecture-design, soc2-prep]
reads: [startup-context]
outputs: [deliverables/engineering/security-review.md]
parallelizable: false
---

# Security Review

## When to Use
- Security audit before launch or enterprise customer onboarding
- Dependency vulnerability scanning
- Auth flow review
- Pen test preparation

## Workflow
1. **Dependency scan** — Use `run_command` for automated vulnerability scanning.
2. **Code pattern search** — Use `grep_search` for common vulnerability patterns.
3. **Auth flow review** — Use `view_file` on authentication and authorization code.
4. **CVE lookup** — Use `search_web` for known vulnerabilities in flagged dependencies.
5. **OWASP assessment** — Check each of the Top 10 categories.
6. **Produce report** — Findings with severity, OWASP classification, and remediation.

## Antigravity Execution
### Automated Scanning
```
run_command("npm audit --json")
run_command("pip-audit --format json")
run_command("cargo audit")
run_command("trivy fs --security-checks vuln .")
```

### Pattern Detection
```
grep_search(".", "eval(|exec(|system(", includes=["*.js", "*.py"])
grep_search(".", "password|secret|api.key|token", includes=["*.env", "*.yml", "*.json"])
grep_search(".", "innerHTML|dangerouslySetInnerHTML", includes=["*.tsx", "*.jsx", "*.vue"])
grep_search(".", "SELECT.*\\+|INSERT.*\\+", includes=["*.js", "*.py", "*.ts"])
```

### CVE Lookup
```
search_web("[package name] [version] CVE vulnerability")
```

## OWASP Top 10 Checks
1. **Injection** — User inputs parameterized?
2. **Broken Auth** — Sessions secure? Tokens rotated? Passwords hashed?
3. **Sensitive Data Exposure** — Secrets in env vars? PII encrypted?
4. **XXE** — XML parsing safe?
5. **Broken Access Control** — Every endpoint checks authorization?
6. **Misconfiguration** — Debug modes off? CORS restrictive?
7. **XSS** — Outputs encoded?
8. **Insecure Deserialization** — Untrusted objects validated?
9. **Vulnerable Components** — Dependencies current?
10. **Insufficient Logging** — Auth failures logged?

## Multi-Agent Handoff
- **Before**: `code-review` identifies security concerns
- **After**: `soc2-prep` (compliance agent) for compliance-level security documentation

## Related Skills
- `code-review` — general code quality review
- `architecture-design` — review architecture for threat vectors
- `soc2-prep` — compliance documentation
