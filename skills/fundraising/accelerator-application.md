---
name: accelerator-application
description: When the user wants to apply to startup accelerators, incubators, or fellowship programs. Also use when the user mentions "YC application", "Techstars", "accelerator", or "apply to programs".
agent: research
tools: [search_web, browser_subagent, read_url_content, write_to_file]
related: [pitch-deck, fundraising-email, investor-research]
reads: [startup-context]
outputs: [deliverables/fundraising/accelerator-plan.md]
parallelizable: false
---

# Accelerator Application

## When to Use
- Founder wants to apply to Y Combinator, Techstars, or other accelerator programs
- Founder wants to identify which accelerators are the best fit
- Founder wants help drafting application essays and preparing for interviews
- Founder wants to batch-apply to multiple programs efficiently

## Context Required
Company stage, product, traction metrics, founder backgrounds, what the founder wants from an accelerator, industry/vertical, geography, previous applications.

## Workflow
1. **Match accelerators** — Filter the directory below by stage, sector, geography, and terms. Use `search_web` to check current deadlines. Recommend 5-10 programs.
2. **Research preferences** — Use `read_url_content` to review recent cohort companies and partner bios. Use `search_web` for published advice from each accelerator.
3. **Draft core narrative** — Write foundational answers: what you do, problem, why now, why this team, traction, unfair advantage.
4. **Customize per application** — Adapt to each program's questions, word limits, and culture.
5. **Prepare the video** — Draft a 1-2 minute video script.
6. **Interview prep** — Draft answers to common questions.

## Antigravity Execution
### Deadline Check (Browser Agent)
```
browser_subagent("Navigate to [accelerator website], find current application deadlines, batch number, and any changes to terms or process")
```

### Research Phase
```
search_web("YC application tips 2025 2026 what they look for")
search_web("[accelerator name] recent cohort companies portfolio")
read_url_content("https://www.ycombinator.com/apply")
```

## Top US Accelerators Directory (40+)

### Tier 1 — Generalist, Top-Tier
| Program | Website | Investment | Equity | Duration | Best For |
|---------|---------|-----------|--------|----------|----------|
| Y Combinator | ycombinator.com | $500K | 7% | 3 months | Technical founders, fast growth |
| Techstars | techstars.com | $120K | 6% | 3 months | Coachable founders, mentor network |
| 500 Global | 500.co | $150K | 5% | 4 months | International, diverse founders |
| Antler | antler.co | $250K | 8-10% | 6 months | Pre-team/pre-idea founders |
| Launch Accelerator | launchaccelerator.co | $100K | 6% | 3 months | Consumer and SaaS |
| Entrepreneur First | joinef.com | $80-125K | ~10% | 6 months | Pre-team, co-founder matching |
| South Park Commons | southparkcommons.com | Fellowship | No equity | Ongoing | Experienced operators exploring |
| Pioneer | pioneer.app | $20K | 1% | Remote | Very early, global, remote |
| HF0 | hf0.com | Fellowship | No equity | Ongoing | Deeply technical founders |

### Tier 2 — Sector-Specific
| Program | Focus | Investment |
|---------|-------|-----------|
| a16z Speedrun | Consumer tech | $750K |
| Neo | Enterprise / deep tech | Varies |
| Alchemist | Enterprise sales | $36K |
| Dreamit Ventures | HealthTech, UrbanTech | $50-100K |
| Plug and Play | Industry verticals | Varies (no equity) |
| Indie Bio | Biotech / life sciences | $250K |
| HAX | Hardware / deep tech | $250K |
| Google for Startups | AI, Cloud | $0 (no equity) |
| Microsoft for Startups | Cloud / AI | Credits (no equity) |

*Note: Terms change frequently. Use `search_web` to verify current terms.*

## Frameworks & Best Practices
- **YC:** Founders who build fast. Technical co-founders. Clear thinking, not polish.
- **Techstars:** Coachability and self-awareness. Market size. They call references.
- **Application writing**: Lead with what you've built. Use specific numbers. Show velocity. Be honest about what's not working. Write at 6th-grade reading level.

## Multi-Agent Handoff
- **Research phase** (research agent): Deadline checking, program matching, cohort research
- **Content phase** (content agent): Application drafting, video scripting, interview prep

## Related Skills
- `pitch-deck` — accelerator interviews often involve a short pitch
- `fundraising-email` — for follow-up communication with program partners
