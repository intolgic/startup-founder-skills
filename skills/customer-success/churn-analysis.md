---
name: churn-analysis
description: When the user needs to identify at-risk accounts, understand why customers leave, reduce churn, or create win-back campaigns.
agent: strategy
tools: [sequential-thinking, write_to_file, search_web]
related: [feedback-synthesis, onboarding-flow, email-marketing]
reads: [startup-context]
outputs: [deliverables/customer-success/churn-analysis.md]
parallelizable: true
---

# Churn Analysis

## When to Use
- Churn rate is increasing or above benchmarks
- Founder needs to understand why customers leave
- Designing retention experiments or win-back campaigns
- Building customer health scores

## Workflow
1. **Define churn** — What counts as churned for this business (cancellation, non-renewal, inactivity).
2. **Analyze drivers** — Use `sequential-thinking` for structured root cause analysis.
3. **Research benchmarks** — Use `search_web` for industry churn benchmarks.
4. **Design health score** — Leading indicators that predict churn.
5. **Design interventions** — Save plays for at-risk accounts, win-back for churned.
6. **Deliver** — Save to `deliverables/customer-success/`.

## Antigravity Execution
```
search_web("[industry] SaaS churn rate benchmarks 2025")
search_web("customer health score leading indicators B2B SaaS")
```

## Churn Driver Categories
- **Product**: Missing features, bugs, poor UX
- **Value**: Not seeing ROI, underutilization
- **Support**: Poor response times, unresolved issues
- **Price**: Cost sensitivity, competitor pricing
- **Fit**: Wrong ICP, grew out of the product
- **Champion loss**: Key user left the organization

## Related Skills
- `feedback-synthesis` — customer feedback revealing churn drivers
- `onboarding-flow` — poor onboarding causes early churn
- `email-marketing` — win-back email campaigns
