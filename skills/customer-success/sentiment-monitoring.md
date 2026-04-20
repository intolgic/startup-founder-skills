---
name: sentiment-monitoring
description: When the user wants to monitor reviews and mentions about their own product.
agent: intelligence
tools: [browser_subagent, search_web, write_to_file]
related: [review-mining, feedback-synthesis, churn-analysis, community-discovery]
reads: [startup-context]
outputs: [deliverables/intelligence/sentiment-report.md]
parallelizable: true
---

# Sentiment Monitoring

## When to Use
- Monitor your own product's reviews and public mentions
- Track brand sentiment across platforms
- Draft responses to reviews
- Detect emerging issues before they become crises

## Workflow
1. **Define monitoring surface** — Your product on G2, Capterra, Trustpilot, App Store, Play Store, Reddit, Twitter/X.
2. **Scan platforms** — Use `browser_subagent` and `search_web` for mentions and reviews.
3. **Categorize sentiment** — Positive, neutral, negative. Track trends.
4. **Draft responses** — For negative reviews, draft empathetic, helpful responses.
5. **Detect patterns** — Emerging complaints that signal product issues.
6. **Deliver** — Save to `deliverables/intelligence/`.

## Antigravity Execution
```
browser_subagent("Navigate to G2.com, search for [our product], extract recent reviews with ratings")
search_web("[our product name] review complaint issue Reddit Twitter")
search_web("site:reddit.com [our product name]")
```

## Threat Level for Sentiment
- **Green**: Mostly positive, minor complaints addressed
- **Yellow**: Recurring complaint theme emerging
- **Orange**: Multiple negative reviews on the same issue
- **Red**: Viral negative sentiment, press coverage of issues

## Related Skills
- `review-mining` — mining competitor reviews (this skill monitors YOUR reviews)
- `feedback-synthesis` — analyzing internal feedback
- `churn-analysis` — sentiment issues drive churn
