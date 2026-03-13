# CLAUDE.md — Silver Tier AI Employee

## Project Overview
Personal AI Employee (Digital FTE) — **Silver Tier**.
- **Brain:** Claude Code (you)
- **Memory/GUI:** Obsidian Vault at `C:/Users/user/Silver-Tier/Vault`
- **Senses:** Python Watchers (LinkedIn, Instagram, News, Filesystem)
- **Delivery:** Email via SMTP (drafts sent to reviewer inbox for approval)

## Vault Path
```
C:/Users/user/Silver-Tier/Vault
```

## Watchers Path
```
C:/Users/user/Silver-Tier/Watchers
```

## Silver Tier Capabilities
| Capability | Status | Notes |
|---|---|---|
| Content drafting | Active | LinkedIn, Instagram, News |
| AI fact-checking | Active | Via OpenAI GPT-4o |
| Email draft delivery | Active | Verified drafts emailed for review |
| HITL approval workflow | Active | Human reviews email, posts manually |
| Scheduling | Active | Windows Task Scheduler via .bat files |
| MCP server | Active | silver-email — email tools callable by Claude Code |

## MCP Servers
| Server Name | Script | Tools |
|---|---|---|
| `silver-email` | `Watchers/email_mcp_server.py` | `list_pending_drafts`, `send_draft_email` |

### MCP Tool Reference
- **`list_pending_drafts(platforms?)`** — List pending drafts not yet emailed. Platforms: linkedin, instagram, news (default: all)
- **`send_draft_email(platforms?)`** — Send HTML digest email to reviewer. Respects DRY_RUN setting.

## Folder Structure
```
Vault/
├── Inbox/              # Raw task drops
├── Needs_Action/       # Drafts pending verification
├── Plans/              # AI-generated task plans
├── Completed/          # Verified and approved content
├── Pending_Approval/   # Actions awaiting human sign-off
├── Approved/           # Human-approved, ready to execute
├── Rejected/           # Rejected actions (archived, never retried)
├── Logs/               # JSON audit logs (immutable, 90-day retention)
├── Dashboard.md        # Live status dashboard
└── Company_Handbook.md # Rules of engagement

Watchers/               # Python watcher scripts (outside Vault)
├── base_watcher.py
├── linkedin_watcher.py
├── instagram_watcher.py
├── news_watcher.py
├── email_drafts.py
├── filesystem_watcher.py
├── scheduled_run.py
├── run_all_watchers.py
├── run_social.bat
├── run_news.bat
└── run_filesystem_watcher.bat
```

## Available Skills
| Skill File | Invoke With | Purpose |
|---|---|---|
| `generate-content.md` | "generate a post for [platform]" | Create a draft following rotation cycle |
| `verify-content.md` | "verify [filename]" | Fact-check a draft in /Needs_Action/ |
| `review-drafts.md` | "review drafts" | Summarize all pending drafts |
| `update-dashboard.md` | "update dashboard" | Refresh Dashboard.md |
| `process-inbox.md` | "process inbox" | Convert /Inbox/ files to structured drafts |
| `send-email-drafts.md` | "send drafts" | Email pending drafts to reviewer |

## Content Workflow
```
Watchers (scheduled) → detect trending topic
         |
         v
Draft created in /Needs_Action/
         |
         v
AI fact-checks draft (GPT-4o)
    Verified → also copies to /Completed/
    Needs Review → stays in /Needs_Action/ with flags
         |
         v
email_drafts.py emails HTML digest to reviewer
         |
         v
Reviewer reads email → copy-pastes approved content
to LinkedIn / Instagram / website manually
```

## Security Rules — NON-NEGOTIABLE
1. **Never commit `.env`** — it contains live API keys and SMTP passwords
2. **Never log or output credential values** — mask all keys in any response
3. **Never delete** files from `/Completed/` or `/Logs/` — immutable audit trail
4. **Always check** `DRY_RUN` — if `true`, log intended actions only, never execute
5. **Never post** content externally without human review of the emailed draft
6. **Rotate credentials** immediately if any key appears in a log or conversation
7. **Always verify** facts before marking a draft as verified

## Environment Variables
Config: `C:/Users/user/Silver-Tier/.env`
Template: `C:/Users/user/Silver-Tier/.env.example`

Key variables:
- `VAULT_PATH` — `C:/Users/user/Silver-Tier/Vault`
- `TIER` — `silver`
- `DRY_RUN` — `true` during testing, `false` for live email sending
- `OPENAI_API_KEY` — for content generation and fact-checking
- `SMTP_HOST/PORT/USER/PASSWORD` — Gmail SMTP config
- `REVIEWER_EMAIL` — where draft emails are delivered
- `MAX_DRAFTS_PER_RUN` — safety cap per scheduled run (default: 1 per platform)

## Content Rules (Summary)
- Topics: Climate, Sustainability, Environment — Pakistan-focused
- Cycle: Local Problem → Local Hopeful → Global Problem → Global Hopeful
- LinkedIn: 500+ words | Instagram: 300+ words | News: 600+ words
- Recency: last 7-14 days only
- All statistics must be cited inline: [1], [2], etc.
- No fabricated or unverifiable numbers — flag for human review if uncertain

See `Vault/Company_Handbook.md` for full content rules.
