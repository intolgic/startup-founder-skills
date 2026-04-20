---
name: sourcing-outreach
description: When the user needs to write recruiting outreach — LinkedIn inmails, cold emails to candidates, and referral requests.
agent: content
tools: [search_web, write_to_file, browser_subagent]
related: [job-description, interview-kit]
reads: [startup-context]
outputs: [deliverables/recruiting/sourcing-outreach.md]
parallelizable: true
---

# Sourcing Outreach

## When to Use
- Founder needs to write a compelling LinkedIn inmail to a candidate
- Founder needs cold email templates for recruiting
- Founder needs referral request messages

## Workflow
1. **Read context** — Role, company stage, what makes this opportunity compelling.
2. **Research the candidate** — Use `search_web` for their background, projects, interests.
3. **Draft the message** — Lead with why them specifically, not what you need.
4. **Create follow-up sequence** — 2-3 touches with different angles.
5. **Deliver** — Save to `deliverables/recruiting/`.

## Antigravity Execution
### Candidate Research
```
search_web("[candidate name] [company] projects talks open source")
browser_subagent("Navigate to [candidate LinkedIn URL], extract recent activity, current role, and tenure")
```

## Message Structure
- **LinkedIn InMail** (150-200 words): Why you reached out to them specifically + what the role is + what makes your startup different + low-friction ask.
- **Cold Email** (100-150 words): Similar structure, slightly more formal.
- **Referral Request** (50-100 words): To mutual connections asking for an introduction.

## Principles
- Founder-to-candidate messages get 3x response rates vs recruiter messages
- Lead with the person's work, not your company's needs
- Be honest about stage and challenges — candidates respect transparency
- One clear CTA: "Would you be open to a 20-minute conversation?"

## Multi-Agent Handoff
- **Before**: `job-description` defines the role
- **Before**: `interview-kit` defines the process they'll go through

## Related Skills
- `job-description` — the role being recruited for
- `interview-kit` — the interview process
