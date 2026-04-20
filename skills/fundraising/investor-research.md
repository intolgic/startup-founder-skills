---
name: investor-research
description: When the user wants to identify, evaluate, or prioritize potential investors for a fundraising round. Also activates when the user asks "who should I pitch?", "find me investors", "build an investor list", or mentions VC/angel targeting.
agent: research
tools: [search_web, read_url_content, browser_subagent, write_to_file]
related: [pitch-deck, fundraising-email]
reads: [startup-context]
outputs: [deliverables/fundraising/investor-list.md]
parallelizable: true
---

# Investor Research

## When to Use

- The founder is preparing to fundraise and needs a target investor list.
- The founder has a list of investors and wants to qualify or prioritize them.
- The founder asks which VCs or angels are a good fit for their stage, sector, or geography.
- The founder wants to understand a specific fund's thesis, portfolio, or decision-making process.

## Context Required

From `startup-context`: stage, sector/category, location, current round target (amount), business model, and any existing investor relationships or warm connections.

From the user: geographic preferences (if any), whether they want VC-only, angel-only, or both, any investors already in conversation, and any firms they want to explicitly avoid (e.g., portfolio conflicts they know about).

## Workflow

1. **Read startup context** — Pull stage, sector, geography, round size, and existing investors from `.antigravity/context/startup-context.md`.
2. **Define investor criteria** — Based on context, establish the filtering parameters: stage match, sector focus, typical check size range, geographic relevance, and portfolio conflict exclusions.
3. **Build the raw list** — Research investors matching the criteria using live web search. For each investor, capture: firm name, partner name, fund stage focus, sector focus, typical check size, recent fund size/vintage, portfolio companies, geographic preference, and a source URL.
4. **Check for conflicts** — Flag any firm that has a portfolio company directly competing with the founder's startup. These go on a "conflicts" list, not the target list.
5. **Score and tier** — Assign each investor to Tier 1 (strong fit, prioritize), Tier 2 (good fit, pursue), or Tier 3 (acceptable fit, use as backfill) using the scoring framework below.
6. **Identify warm paths** — For each Tier 1 investor, suggest how the founder might get a warm intro.
7. **Deliver the target list** — Save to `deliverables/fundraising/investor-list.md`.

## Antigravity Execution

### Parallel Research Phase
Fire multiple searches simultaneously to build the raw list:
```
search_web("[sector] seed VC investors 2025 2026")
search_web("[sector] angel investors active deals")
search_web("top VC firms investing in [stage] [sector] startups")
search_web("[specific VC firm] portfolio companies recent investments")
```

### Deep Dive Phase
For each promising investor, use `read_url_content` to extract details:
```
read_url_content("https://[firm-website]/portfolio")
read_url_content("https://[firm-website]/team/[partner-name]")
```

### Conflict Check
```
search_web("[VC firm] portfolio [competitor category]")
```

### Browser Scraping (when needed)
For investor databases or paginated portfolio pages:
```
browser_subagent("Navigate to [firm portfolio page], scroll through all companies, extract names and descriptions, check for competitors in [our category]")
```

### Deliverable Output
```
write_to_file("deliverables/fundraising/investor-list-[date].md", investor_list)
```

## Output Format

A markdown table with the following columns, grouped by tier:

```
## Tier 1 — High Priority

| Firm | Partner | Stage Focus | Sector Fit | Check Size | Recent Fund | Conflict? | Warm Path | Notes |
|------|---------|-------------|------------|------------|-------------|-----------|-----------|-------|
```

Followed by a "Conflicts" section listing excluded firms and why.
Followed by a "Research Gaps" section listing anything that could not be verified.

## Frameworks & Best Practices

### Investor Qualification Criteria (The 7-Point Filter)

1. **Stage fit** — Does the firm invest at the founder's current stage? A Series B fund will not lead a seed round. This is the first filter and it is binary: pass or fail.
2. **Sector focus** — Does the firm have a stated thesis or track record in the founder's sector? Look at their last 10 investments, not just their website copy.
3. **Check size match** — Does the firm's typical check size align with what the founder needs?
4. **Portfolio conflicts** — Does the firm already have a company in the same space? This is the most common reason pitches are dead-on-arrival.
5. **Fund vintage** — Is the firm actively deploying from a recent fund? A fund raised 4+ years ago is likely in harvest mode.
6. **Geographic relevance** — Some firms only invest locally.
7. **Partner-level interest** — Is there a specific partner whose background aligns with the startup?

### Tiering Framework

- **Tier 1**: Matches on 6-7 criteria. Pursue first.
- **Tier 2**: Matches on 4-5 criteria. Pursue in the second wave.
- **Tier 3**: Matches on 3 criteria. Backfill only.

### Sourcing Investor Information

- **Crunchbase / PitchBook**: Fund size, recent investments, portfolio companies.
- **Firm website**: Stated thesis, partner bios, blog posts that reveal focus areas.
- **Twitter/X and Substack**: Many partners publish their current interests publicly.
- **SEC filings**: Fund size from Form D filings when not publicly disclosed.
- **Portfolio founder back-channels**: The single best diligence on an investor.

### Common Mistakes to Avoid

- **Spraying 200 cold emails** — 30 well-targeted conversations beat 200 cold ones.
- **Ignoring portfolio conflicts** — Founders waste weeks pitching firms that will never invest.
- **Pitching the wrong partner** — At multi-partner firms, the wrong partner will just pass.
- **Targeting only brand-name firms** — Tier 2 and emerging funds are often faster and more founder-friendly.
- **Not tracking your pipeline** — Use a simple spreadsheet or CRM.

### Angel Investor Considerations

- Angels decide faster (days, not weeks) but write smaller checks ($25K-$250K typically).
- Look for angels with operational experience in your sector.
- Angel syndicates can aggregate small checks into a meaningful allocation.
- Be cautious about taking angel money from potential acquirers or competitors.

## Multi-Agent Handoff

- **After this skill**: Hand the investor list to `pitch-deck` (content agent) to tailor the narrative
- **After this skill**: Hand the investor list to `fundraising-email` (content agent) for personalized outreach

## Related Skills

- `pitch-deck` — tailor the deck narrative based on what specific investors care about
- `fundraising-email` — write targeted outreach once the investor list is built

## Examples

**Example prompt**: "We're raising a $2.5M seed round for a developer tools company based in SF. Help me build an investor list."

**Good output snippet** (one Tier 1 entry):

> | Boldstart Ventures | Ed Sim | Pre-seed/Seed | Developer tools, infrastructure | $1-3M | $160M Fund IV (2023) | None | Ed is active on Twitter re: dev tools; check if any portfolio founders overlap with your network | Led seed in [similar company]; blog post on "Why developer experience is the next platform shift" |
