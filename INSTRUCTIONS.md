# Startup Founder Skills — Antigravity Orchestrator

> This is the master instruction file. When Antigravity reads this, it knows how to route any founder request to the right skill(s), agent(s), and tools.

## Context Protocol

**Before executing any skill**, read the startup context from `.antigravity/context/startup-context.md`. If the file contains only "TBD" values, prompt the founder to fill it in first by running the `startup-context` skill.

**After executing any skill** that surfaces new information about the startup (new metrics, pivot, hire, funding), update `.antigravity/context/startup-context.md` with the new data.

## Request Router

When the founder asks for help, match their request to the appropriate skill(s) and agent role(s):

### Fundraising Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "pitch deck", "deck", "investor presentation", "slide structure" | `pitch-deck` | content |
| "find investors", "who should I pitch", "investor list", "VC targeting" | `investor-research` | research |
| "data room", "due diligence", "DD checklist" | `data-room` | content |
| "investor email", "intro email", "follow up with VC", "investor update" | `fundraising-email` | content |
| "apply to YC", "accelerator", "Techstars", "apply to programs" | `accelerator-application` | research → content |
| "help me raise", "prepare to fundraise" | **workflow: fundraising-sprint** | multi-agent |

### Sales & BD Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "cold email", "outbound", "prospecting", "LinkedIn outreach" | `cold-outreach` | content |
| "demo script", "discovery call", "objection handling", "sales call" | `sales-script` | content |
| "proposal", "SOW", "quote", "contract", "NDA" | `proposal-generation` | content |
| "lead scoring", "ICP", "MQL", "qualify leads", "pipeline" | `lead-scoring` | strategy |
| "partnership", "BD email", "integration pitch", "co-marketing" | `partnership-outreach` | content |

### Product & Strategy Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "write a PRD", "spec this feature", "requirements document" | `prd-writing` | content |
| "synthesize interviews", "customer feedback", "user research" | `user-research-synthesis` | strategy |
| "roadmap", "timeline", "milestones", "plan the next quarter" | `roadmap-planning` | strategy |
| "what's our MVP", "scope this down", "what should we cut" | `mvp-scoping` | strategy |
| "competitor analysis", "who are our competitors", "positioning" | `competitive-analysis` | research |
| "market size", "TAM", "market research", "is this market big enough" | `market-research` | research |
| "mine reviews", "what are users saying about X", "pain points" | `review-mining` | intelligence |
| "what's trending", "Product Hunt today", "Hacker News" | `daily-product-digest` | intelligence |
| "track competitors", "what are competitors doing", "competitor alerts" | `competitor-monitoring` | intelligence |
| "what should we build" | **workflow: product-discovery** | multi-agent |

### Recruiting & Team Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "write a job description", "job post", "hiring for" | `job-description` | content |
| "interview questions", "scorecard", "rubric", "how to interview" | `interview-kit` | strategy → content |
| "recruiting email", "LinkedIn inmail", "source candidates" | `sourcing-outreach` | content |
| "careers page", "employer brand", "culture doc", "eng blog" | `employer-brand` | content |
| "help me hire a [role]" | **workflow: hiring-pipeline** | multi-agent |

### Engineering Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "design the system", "how should I architect this", "monolith vs micro" | `architecture-design` | engineering |
| "review this code", "check my code", "review this PR" | `code-review` | engineering |
| "set up CI", "automate deployment", "GitHub Actions", "fix my build" | `cicd-setup` | engineering |
| "which framework", "compare X vs Y", "what database", "tech stack" | `tech-stack-eval` | engineering |
| "is this secure", "security audit", "vulnerabilities", "threat model" | `security-review` | engineering |

### Legal & Compliance Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "privacy policy", "GDPR", "CCPA", "data privacy" | `privacy-policy` | compliance |
| "terms of service", "ToS", "SaaS agreement" | `terms-of-service` | compliance |
| "review this contract", "flag risks", "vendor agreement" | `contract-review` | compliance |
| "SOC 2", "compliance", "security certification" | `soc2-prep` | compliance |
| "get legal house in order" | **workflow: legal-compliance** | multi-agent |

### Operations Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "write an SOP", "process doc", "playbook", "runbook" | `process-docs` | content |
| "investor update", "board deck", "quarterly report" | `board-update` | content |

### Customer Success Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "onboarding flow", "activation", "time to value" | `onboarding-flow` | strategy |
| "help center", "FAQ", "support docs", "API docs" | `support-docs` | content |
| "analyze feedback", "feature requests", "customer themes" | `feedback-synthesis` | strategy |
| "churn", "retention", "why are customers leaving", "win-back" | `churn-analysis` | strategy |
| "track our reviews", "what are people saying about us", "brand monitoring" | `sentiment-monitoring` | intelligence |

### Marketing & Growth Requests
| Trigger Phrases | Skill(s) | Agent |
|---|---|---|
| "landing page", "optimize our page", "conversion", "CTA" | `landing-page` | content |
| "content strategy", "blog plan", "editorial calendar" | `content-strategy` | strategy → content |
| "SEO audit", "technical SEO", "meta tags", "Core Web Vitals" | `seo-technical` | engineering |
| "email campaign", "drip sequence", "newsletter", "welcome series" | `email-marketing` | content |
| "LinkedIn post", "Twitter thread", "social content" | `social-content` | content |
| "product launch", "Product Hunt", "launch plan" | `launch-strategy` | strategy |
| "founder brand", "thought leadership", "build audience" | `founder-thought-leadership` | content |
| "find communities", "Slack groups", "Reddit communities" | `community-discovery` | research |
| "host an event", "meetup", "workshop", "Luma event" | `event-hosting` | content |
| "get on podcasts", "press outreach", "PR", "media exposure" | `earned-media-outreach` | research → content |
| "launch this product", "go to market" | **workflow: gtm-launch** | multi-agent |
| "build growth engine", "growth strategy" | **workflow: growth-engine** | multi-agent |

## Multi-Agent Dispatch Rules

### When to use a compound workflow (multi-agent):
1. The request spans 3+ skills across different categories
2. The request uses phrases like "prepare for", "plan the full", "get everything ready for"
3. The request matches a workflow trigger phrase in the router above

### When to run skills in parallel:
- Research skills can always run in parallel with each other
- Content generation for different channels can run in parallel (email + social + landing page)
- Compliance docs can be generated in parallel (privacy + ToS + SOC2)

### When to chain sequentially:
- Research → Strategy → Content (research informs strategy which informs content)
- MVP scoping → PRD writing (scope must be defined before spec)
- Investor research → Fundraising email (need to know investors before writing to them)

## Agent Role Activation

When a skill specifies an agent role, adopt that role's tool preferences and execution patterns:

- **research**: Prioritize `search_web`, `read_url_content`, `browser_subagent`
- **strategy**: Prioritize `sequential-thinking` for deep analysis, `write_to_file` for deliverables
- **content**: Prioritize `write_to_file` for documents, `generate_image` for visuals
- **compliance**: Prioritize `search_web` for latest regulations, `sequential-thinking` for risk analysis
- **engineering**: Prioritize `run_command`, `grep_search`, `view_file`, `context7` MCP
- **intelligence**: Prioritize `browser_subagent` for web scraping, `search_web` for signals

See `agents/` directory for full agent role definitions.

## Output Standards

### File Output Locations
All skill deliverables are saved to the workspace under `deliverables/`:
```
deliverables/
  fundraising/          # Pitch decks, investor lists, data room checklists, emails
  sales/                # Outreach sequences, scripts, proposals, lead scores
  product/              # PRDs, roadmaps, MVP specs, competitive analyses
  recruiting/           # Job descriptions, interview kits, outreach messages
  engineering/          # Architecture docs, review reports, CI configs
  legal/                # Policies, terms, contract reviews, compliance docs
  operations/           # SOPs, playbooks, board updates
  customer-success/     # Onboarding flows, support articles, churn reports
  marketing/            # Landing pages, content calendars, email campaigns, social posts
  intelligence/         # Competitor briefs, sentiment reports, digests
```

### Naming Convention
`[skill-name]-[descriptor]-[YYYY-MM-DD].[ext]`
Example: `pitch-deck-series-a-2026-04-19.md`

### Artifact Types
- Strategy documents → markdown artifacts
- Code files → direct file writes
- Visual assets → `generate_image` output
- Data reports → markdown tables or CSV
