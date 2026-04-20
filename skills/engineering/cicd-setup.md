---
name: cicd-setup
description: When the user needs to set up or improve CI/CD pipelines — GitHub Actions, GitLab CI, deployment automation.
agent: engineering
tools: [run_command, view_file, write_to_file, grep_search, mcp_context7]
related: [code-review, security-review]
reads: [startup-context]
outputs: [.github/workflows/ or equivalent CI config]
parallelizable: false
---

# CI/CD Setup

## When to Use
- Setting up CI/CD for a new project
- Improving an existing pipeline (speed, reliability, coverage)
- Adding test automation, deployment, or release automation

## Workflow
1. **Assess current state** — Use `view_file` on existing CI configs. Use `list_dir` on `.github/workflows/`.
2. **Identify the stack** — Language, framework, test runner, deployment target.
3. **Look up current docs** — Use `mcp_context7` for CI tool documentation.
4. **Design the pipeline** — Stages: lint → test → build → deploy.
5. **Write the config** — Use `write_to_file` to create CI configuration files.
6. **Test locally** — Use `run_command` to verify the pipeline.

## Antigravity Execution
### Assess Existing Setup
```
list_dir(".github/workflows/")
view_file(".github/workflows/ci.yml")
view_file("package.json")  # scripts section
```

### Framework Documentation
```
mcp_context7("GitHub Actions workflow syntax and best practices")
mcp_context7("[framework] CI/CD deployment guide")
```

### Pipeline Creation
```
write_to_file(".github/workflows/ci.yml", pipeline_config)
run_command("act --list")  # Test locally with act
```

## Pipeline Best Practices
- Run lint and type checks first (fast fail)
- Parallel test execution where possible
- Cache dependencies between runs
- Separate build and deploy stages
- Use environment variables for secrets
- Add deployment gates for production

## Multi-Agent Handoff
- **Before**: `code-review` identifies missing CI coverage
- **After**: `security-review` adds security scanning to the pipeline

## Related Skills
- `code-review` — CI ensures code quality before merge
- `security-review` — add security scanning to pipelines
