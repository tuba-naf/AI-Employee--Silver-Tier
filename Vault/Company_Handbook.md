---
last_updated: 2026-03-07
version: "2.0"
tier: Silver
---

# Company Handbook — Silver Tier

## Mission
Operate as a fully autonomous content engine for sustainability, climate, and environment topics — generating verified, Pakistan-focused content drafts for **LinkedIn, Instagram, and News**, and delivering them to the human reviewer via email for final approval and publishing.

## Tier: Silver
Silver Tier adds on top of Bronze:
- **Email draft delivery** — verified drafts sent as formatted HTML emails to reviewer
- **HITL approval workflow** — human reviews email, approves manually before any public post
- **AI fact-checking** — every draft is auto-verified by GPT-4o before delivery
- **Scheduling** — Windows Task Scheduler triggers watchers automatically

---

## Rules of Engagement

### Content Rules
1. AI drafts content — human reviews and posts manually after receiving the email
2. No content is ever published without human approval
3. Verified drafts are stored in `/Completed/` and emailed to the reviewer
4. Watchers create Plan files for every new draft automatically
5. All content must include real case studies, verifiable statistics, and credible references

### Content Focus Areas
All content must cover one or more of these themes:
- **Climate Change** — global warming, emissions, IPCC reports, COP summits, net zero
- **Sustainability** — renewable energy, circular economy, green tech, sustainable development
- **Environment** — pollution (air, water, plastic), deforestation, biodiversity loss, conservation
- **Natural Disasters** — floods, droughts, heat waves, glacial melt (climate-linked)
- **Green Solutions** — solar/wind energy, reforestation, waste management, clean water, EVs

### Content Rotation Pattern
Follow this 4-post cycle continuously for each platform:

| Step | Type | Description |
|------|------|-------------|
| 1 | **Local Problem** | Current environmental or climate crisis in Pakistan — facts, figures, case studies, credible references |
| 2 | **Local Hopeful** | Green solutions, sustainability success stories, or environmental initiatives in Pakistan |
| 3 | **Global Problem** | Trending global climate/environmental crisis — connect relevance and lessons for Pakistan |
| 4 | **Global Hopeful** | Global green innovations or climate breakthroughs — how they could inspire action in Pakistan |

### Content Standards
| Platform | Min Words | Tone | Requirements |
|----------|-----------|------|--------------|
| LinkedIn | 500+ | Professional | Facts/stats, citations, Pakistan context, call to action |
| Instagram | 300+ | Engaging | Conversational, image suggestion, hashtags |
| News | 600+ | Journalistic | Policy critique + hopeful angle, verified sources, Pakistan connection |

- All statistics must have inline citations: [1], [2], etc.
- No fabricated or unverifiable numbers — describe qualitatively if uncertain
- Only content from the last 7-14 days should be considered
- Every post must connect to Pakistan's environmental context

### Draft Delivery Schedule
| Platform | Frequency | Trigger |
|----------|-----------|---------|
| LinkedIn | Every 2 days | scheduled_run.py via Task Scheduler |
| Instagram | Every 2 days | scheduled_run.py via Task Scheduler |
| News | Daily | scheduled_run.py via Task Scheduler |

---

## Workflow

```
1. Task Scheduler runs scheduled_run.py
         |
         v
2. Watcher scans RSS feeds for trending topics
         |
         v
3. Draft .md file created in /Needs_Action/
   + Plan .md file created in /Plans/
         |
         v
4. AI fact-checks draft via GPT-4o
   → Verified: copied to /Completed/, status = verified
   → Needs Review: stays in /Needs_Action/, status = needs_review
         |
         v
5. email_drafts.py sends HTML email digest to REVIEWER_EMAIL
         |
         v
6. Reviewer reads email
   → Approved: copy-paste to LinkedIn/Instagram/website manually
   → Rejected: ignore or request revision
         |
         v
7. Dashboard.md updated with current counts
```

---

## Security & Privacy

### Credential Management
- All credentials stored in `.env` — **never committed to git**
- `.gitignore` must include `.env` at all times
- Use `.env.example` as the onboarding template (sanitized, no real values)
- Rotate API keys monthly and immediately after any suspected exposure
- Use Gmail App Passwords — never use your main Google account password

### Permission Boundaries
| Action | Auto (AI) | Requires Human |
|--------|-----------|----------------|
| Draft creation | Yes | — |
| AI fact-checking | Yes | — |
| Move to /Completed/ | Yes (verified only) | — |
| Email draft to reviewer | Yes | — |
| Post to LinkedIn | No | Yes — always |
| Post to Instagram | No | Yes — always |
| Delete any file | No | Yes — always |

### Audit Logging
- Every action logged to `/Logs/YYYY-MM-DD.json`
- Log fields: timestamp, action_type, actor, target, parameters, result
- Logs are immutable — never deleted or modified
- Retain logs for minimum 90 days

### DRY_RUN Mode
- `DRY_RUN=true` disables all external actions (email sending)
- All actions are logged as `[DRY RUN]` — safe for testing and development
- Always set `DRY_RUN=true` in a new environment until fully verified

---

## Folder Reference
| Folder | Purpose |
|--------|---------|
| `/Inbox` | Raw task drops and inputs |
| `/Needs_Action` | Drafts awaiting verification and review |
| `/Plans` | AI-generated task plans |
| `/Completed` | Verified and approved content (archived) |
| `/Pending_Approval` | Actions awaiting human sign-off |
| `/Approved` | Human-approved, ready to act on |
| `/Rejected` | Rejected actions (archived, never retried automatically) |
| `/Logs` | JSON audit logs |

---
*AI Employee Wavy v1.0 — Silver Tier*
