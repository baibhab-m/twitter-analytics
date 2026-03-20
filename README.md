# Twitter/X Community Monitor

A modular, read-only Twitter/X community monitoring skill for AI agent platforms ([OpenClaw](https://openclaw.com), Claude Code, and compatible systems).

On install, it asks for your company name and Twitter handle — then runs autonomously, delivering daily brand health reports, issue tracking, feature request boards, sentiment analysis, and escalation alerts.

## Features

| # | Use Case | How to Trigger |
|---|----------|----------------|
| 1 | **Daily Brand Health Report** | Automatic (24h cycle) or `"run daily report"` |
| 2 | **Issue Categorization & Trending** | `"what issues are trending"` |
| 3 | **Feature Request Tracking** | `"what features are people asking for"` |
| 4 | **Brand Pulse & Sentiment** | `"how is Twitter feeling about us"` |
| 5 | **Escalation Alerts** | `"any escalations"` / `"viral complaints"` |
| 6 | **Topic Deep Dive** | `"what are people saying about [topic]"` |
| 7 | **Sentiment on Feature/Change** | `"how does Twitter feel about [feature]"` |
| 8 | **Competitive Mentions** | `"what are people saying about competitors"` |
| 9 | **Influencer & Champion Tracking** | `"who are our biggest advocates"` |
| 10 | **Weekly Digest** | `"weekly summary"` |

All use cases are triggered by **plain English** — just ask.

## Prerequisites

- [bird CLI](https://github.com/steipete/bird) (`@steipete/bird`) — Twitter/X GraphQL client
- Twitter/X authentication cookies (`auth_token` and `ct0`)

## Quick Start

### 1. Install the bird CLI

```bash
npm install -g @steipete/bird
```

### 2. Set up authentication

Extract your Twitter cookies from browser DevTools (Application > Cookies > x.com):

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

Open your agent session. The skill detects it's unconfigured and walks you through setup:

1. **Product name** — e.g., "Acme Cloud"
2. **Twitter handle(s)** — e.g., `@acmecloud`
3. **Search keywords** (optional) — additional terms to track
4. **Competitor handles** (optional) — for competitive intelligence
5. **Categories** (optional) — auto-detected if left blank

Once configured, say `"run daily report"` anytime, or set up a recurring schedule for hands-free monitoring.

## Architecture

This is a **prompt-based skill** — a single `SKILL.md` file with zero runtime code, zero dependencies, and no database. The LLM handles all intelligence: classification, sentiment analysis, trending detection, and deduplication.

```
┌─────────────────────────────────────────┐
│            Agent Platform               │
│  (OpenClaw / Claude Code / compatible)  │
├─────────────────────────────────────────┤
│           SKILL.md (this skill)         │
│  ┌─────────┐ ┌──────────┐ ┌─────────┐  │
│  │ Config  │ │  Rules   │ │10 Use   │  │
│  │ Block   │ │ & Format │ │ Cases   │  │
│  └────┬────┘ └──────────┘ └─────────┘  │
│       │                                 │
│       ▼                                 │
│  ┌─────────────────────────────┐        │
│  │  bird CLI (@steipete/bird)  │        │
│  │  Twitter/X GraphQL API      │        │
│  └─────────────────────────────┘        │
└─────────────────────────────────────────┘
```

- **Data source:** `bird` CLI — Twitter/X GraphQL API via cookie auth
- **Read-only:** Never tweets, replies, likes, follows, or modifies anything
- **Modular:** Works with any product — just provide the handle and keywords
- **Stateless:** No local storage; scan state lives in the config block

## Scheduling

| Method | Persistence | Setup |
|--------|-------------|-------|
| `/loop 24h` | Session only (max 7 days) | Simplest — just type it in your session |
| System cron | Persistent across reboots | `crontab -e` — add a daily job |
| External scheduler | Persistent, cloud-native | GitHub Actions, AWS EventBridge, etc. |

See the "Setting Up the 24-Hour Monitoring Cycle" section in `SKILL.md` for detailed instructions.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `bird: command not found` | `npm install -g @steipete/bird` |
| Missing credentials | Export `AUTH_TOKEN` and `CT0` env vars |
| Auth token expired | Re-extract cookies from browser DevTools |
| No tweets found | Broaden search keywords or increase lookback window |
| Rate limited | Reduce `max_tweets_per_query` or increase scan interval |

## License

[MIT](LICENSE)
