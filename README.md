# Twitter/X Community Monitor

Read-only Twitter/X community monitoring skill for [OpenClaw](https://openclaw.com) and Claude Code.

Scans mentions, hashtags, and keywords every 24 hours — categorizes issues, tracks feature requests, detects trending problems, and delivers a brand health pulse.

## What It Does

| # | Use Case | Trigger |
|---|----------|---------|
| 1 | **Daily Brand Health Report** | Automatic / "run daily report" |
| 2 | **Issue Categorization & Trending** | "what issues are trending" |
| 3 | **Feature Request Tracking** | "what features are people asking for" |
| 4 | **Brand Pulse & Sentiment** | "how is Twitter feeling about us" |
| 5 | **Escalation Alerts** | "any escalations" / "viral complaints" |
| 6 | **Topic Deep Dive** | "what are people saying about [topic]" |
| 7 | **Sentiment on Feature/Change** | "how does Twitter feel about [feature]" |
| 8 | **Competitive Mentions** | "what are people saying about competitors" |
| 9 | **Influencer & Champion Tracking** | "who are our biggest advocates" |
| 10 | **Weekly Digest** | "weekly summary" |

All use cases are triggered by **plain English** — just ask.

## Quick Start

### 1. Install the bird CLI

```bash
npm install -g @steipete/bird
```

### 2. Set up authentication

Get your Twitter cookies from browser Developer Tools (Application → Cookies → x.com):

```bash
export AUTH_TOKEN="your_auth_token"
export CT0="your_ct0_cookie"
```

Verify:
```bash
bird whoami --plain
```

### 3. Install the skill

**OpenClaw:**
```bash
mkdir -p ~/.openclaw/workspace/skills/twitter-community-monitor
cp SKILL.md ~/.openclaw/workspace/skills/twitter-community-monitor/SKILL.md
```

**Claude Code:**
```bash
mkdir -p ~/.claude/skills/twitter-community-monitor
cp SKILL.md ~/.claude/skills/twitter-community-monitor/SKILL.md
```

### 4. Start monitoring

Open your agent. The skill auto-detects it's unconfigured and asks for:
1. Product name
2. Twitter handle(s) to monitor
3. Search keywords (optional)
4. Competitor handles (optional)
5. Categories (optional — auto-detected if blank)

That's it. Say "run daily report" anytime, or set up a `/loop 24h` for automatic daily scans.

## Architecture

This is a **prompt-based skill** — a single `SKILL.md` file with no runtime code, no dependencies, no database. The LLM (Claude) does all the intelligence: classification, trending, sentiment analysis, deduplication.

- **Data source:** `bird` CLI (`@steipete/bird`) — Twitter/X GraphQL API
- **Read-only:** Never tweets, replies, likes, or modifies anything
- **Modular:** Works with any product — just configure the handle and keywords

## Scheduling

| Method | Persistence | Setup |
|--------|-------------|-------|
| `/loop 24h` | Session only (max 7 days) | Easiest — just type it |
| System cron | Persistent | `crontab -e` → add daily job |
| External scheduler | Persistent | GitHub Actions, AWS EventBridge, etc. |

See the "Setting Up the 24-Hour Monitoring Cycle" section in SKILL.md for details.

## License

MIT
