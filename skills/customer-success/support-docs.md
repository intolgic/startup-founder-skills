---
name: support-docs
description: When the user needs to create help center articles, FAQs, troubleshooting guides, or API documentation.
agent: content
tools: [write_to_file, view_file, mcp_context7, grep_search]
related: [process-docs, onboarding-flow]
reads: [startup-context]
outputs: [deliverables/customer-success/support-docs.md]
parallelizable: true
---

# Support Docs

## When to Use
- Creating help center articles or FAQs
- Writing API documentation
- Building troubleshooting guides
- Creating getting-started guides

## Workflow
1. **Identify the topic** — What users need help with.
2. **Read the codebase** — Use `view_file` and `grep_search` to understand the actual implementation.
3. **Look up framework docs** — Use `mcp_context7` for accurate API references.
4. **Draft the doc** — Follow the structure for the doc type.
5. **Deliver** — Save to `deliverables/customer-success/`.

## Antigravity Execution
```
view_file("src/api/routes.ts")  # Understand actual API endpoints
grep_search(".", "router\\.get|router\\.post", includes=["*.ts", "*.js"])
mcp_context7("[framework] API documentation patterns")
```

## Doc Types
- **How-to guide**: Task-oriented, step-by-step instructions
- **FAQ**: Question-answer format, grouped by topic
- **API reference**: Endpoints, parameters, response schemas, examples
- **Troubleshooting**: Problem → Cause → Solution format
- **Getting started**: Minimal steps to first success

## Related Skills
- `process-docs` — internal documentation
- `onboarding-flow` — docs that support onboarding
