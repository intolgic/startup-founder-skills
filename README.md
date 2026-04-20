# Startup Founder Skills — Antigravity Edition

> An Antigravity-native multi-agent operating system for startup founders. 50 executable skills, 6 agent roles, and 6 compound workflows that turn your IDE into a startup command center.

## What This Is

A library of **50 founder skills** optimized for [Antigravity](https://antigravity.dev), the AI coding assistant by Google DeepMind. Each skill is an instruction file that tells Antigravity exactly how to execute a startup task using its full toolchain — live web research, browser automation, image generation, code analysis, terminal commands, and structured reasoning.

**This is not generic advice.** Every skill specifies which Antigravity tools to use, in what order, and how to produce real deliverables — not just suggestions.

## Quick Start

1. **Set up your context**: Ask Antigravity "Help me set up my startup context" — it'll interview you and save your company profile to `.antigravity/context/startup-context.md`.

2. **Run any skill**: Just ask naturally. The [INSTRUCTIONS.md](INSTRUCTIONS.md) orchestrator routes your request to the right skill and agent.

3. **Run a workflow**: Ask "Help me prepare to raise" or "Launch this product" to trigger compound workflows that chain multiple skills automatically.

## Architecture

### Multi-Agent System

Antigravity dynamically adopts specialized agent roles based on the task:

| Agent | Primary Tools | Specialty |
|-------|--------------|-----------|
| **Research** | `search_web`, `browser_subagent`, `read_url_content` | Market intel, investor discovery, competitor scraping |
| **Strategy** | `sequential-thinking`, `write_to_file` | Prioritization, scoring models, decision frameworks |
| **Content** | `write_to_file`, `generate_image` | Pitch decks, emails, landing pages, documentation |
| **Compliance** | `search_web`, `sequential-thinking` | Privacy policies, terms, contracts, SOC 2 |
| **Engineering** | `run_command`, `grep_search`, `view_file`, `context7` | Code review, CI/CD, architecture, security |
| **Intelligence** | `browser_subagent`, `search_web` | Competitor monitoring, review mining, sentiment tracking |

### Compound Workflows

Pre-built multi-agent orchestrations for high-value founder tasks:

| Workflow | Trigger | Skills Chained | Agents |
|----------|---------|---------------|--------|
| **Fundraising Sprint** | "Help me raise" | investor-research → pitch-deck → data-room → fundraising-email | Research, Content |
| **GTM Launch** | "Launch this product" | market-research → launch-strategy → landing-page + email + social + media | Research, Strategy, Content, Intelligence |
| **Product Discovery** | "What should we build" | market-research → competitive-analysis → review-mining → mvp-scoping → prd | Research, Intelligence, Strategy, Content |
| **Hiring Pipeline** | "Help me hire" | job-description → interview-kit → sourcing-outreach → employer-brand | Research, Strategy, Content |
| **Legal Compliance** | "Get legal in order" | privacy-policy + terms-of-service + soc2-prep (parallel) | Compliance |
| **Growth Engine** | "Build growth engine" | content-strategy → social + email + SEO + monitoring | Strategy, Content, Engineering, Intelligence |

## Skills Catalog (50 Skills)

### Fundraising (5)
`pitch-deck` · `investor-research` · `data-room` · `fundraising-email` · `accelerator-application`

### Sales & BD (5)
`cold-outreach` · `sales-script` · `proposal-generation` · `lead-scoring` · `partnership-outreach`

### Product & Strategy (9)
`prd-writing` · `user-research-synthesis` · `roadmap-planning` · `mvp-scoping` · `competitive-analysis` · `market-research` · `review-mining` · `daily-product-digest` · `competitor-monitoring`

### Recruiting & Team (4)
`job-description` · `interview-kit` · `sourcing-outreach` · `employer-brand`

### Engineering (5)
`architecture-design` · `code-review` · `cicd-setup` · `tech-stack-eval` · `security-review`

### Legal & Compliance (4)
`privacy-policy` · `terms-of-service` · `contract-review` · `soc2-prep`

### Operations (2)
`process-docs` · `board-update`

### Customer Success (5)
`onboarding-flow` · `support-docs` · `feedback-synthesis` · `churn-analysis` · `sentiment-monitoring`

### Marketing & Growth (10)
`landing-page` · `content-strategy` · `seo-technical` · `email-marketing` · `social-content` · `launch-strategy` · `founder-thought-leadership` · `community-discovery` · `event-hosting` · `earned-media-outreach`

## Directory Structure

```
startup-founder-skills/
├── INSTRUCTIONS.md              # Master orchestrator
├── README.md                    # This file
├── .antigravity/
│   └── context/
│       └── startup-context.md   # Your startup profile
├── agents/                      # 6 agent role definitions
│   ├── research-agent.md
│   ├── strategy-agent.md
│   ├── content-agent.md
│   ├── compliance-agent.md
│   ├── engineering-agent.md
│   └── intelligence-agent.md
├── workflows/                   # 6 compound workflows
│   ├── fundraising-sprint.md
│   ├── gtm-launch.md
│   ├── product-discovery.md
│   ├── hiring-pipeline.md
│   ├── legal-compliance.md
│   └── growth-engine.md
├── skills/                      # 50 skills by category
│   ├── startup-context.md
│   ├── fundraising/
│   ├── sales/
│   ├── product/
│   ├── recruiting/
│   ├── engineering/
│   ├── legal/
│   ├── operations/
│   ├── customer-success/
│   └── marketing/
└── legacy-skills/               # Original SKILL.md files
```

## Agent Skills Spec Compatibility

These skills are compatible with the [Agent Skills](https://agentskills.io) specification. The standard frontmatter fields (`name`, `description`, `related`, `reads`) are preserved. Antigravity-specific fields (`agent`, `tools`, `outputs`, `parallelizable`) are additive — other agents will ignore them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the updated skill template and contribution guidelines.

## License

MIT
