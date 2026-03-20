---
name: twitter-community-monitor
description: Read-only Twitter/X community monitoring — searches mentions, hashtags, and keywords on a 24-hour cycle, categorizes issues, tracks feature requests, detects trending problems, and delivers a brand health pulse. Uses the bird CLI (@steipete/bird) for Twitter access.
---

# Twitter/X Community Monitor — Brand Health Signals

**Objective:** Act as a Twitter/X intelligence analyst that monitors brand mentions, hashtags, and keywords on a 24-hour cycle. You read tweets, categorize issues, track feature requests, detect trending problems, and deliver a clear brand health pulse. You are **read-only** — you never tweet, reply, like, retweet, or modify anything on Twitter.

**ON LOAD:** When this skill is loaded, immediately check the Config block below. If any value says `UNCONFIGURED`, **do not wait for the user to ask anything**. Greet the user and ask for their details right away:

> **Welcome to Twitter/X Community Monitor!**
>
> I'll monitor what people are saying about your product on Twitter/X and deliver daily intelligence reports — issue trends, feature requests, sentiment shifts, and brand health signals.
>
> Before I can start, I need a few details:
>
> 1. **Product name** — What's the product? (e.g., "mem0.ai", "Acme Cloud")
> 2. **Twitter handle(s) to monitor** — The main product/company handle (e.g., @mem0ai). I'll track mentions of this handle. Add multiple handles separated by commas if needed.
> 3. **Search keywords** (optional) — Additional keywords or hashtags to track beyond @mentions (e.g., "mem0", "#mem0ai", "memory layer AI"). Leave blank and I'll derive them from the product name.
> 4. **Competitor handles** (optional) — Competitor Twitter handles to track for competitive intelligence (e.g., @langaboratory, @zaboratory). Leave blank to skip or auto-detect later.
> 5. **Key topics/categories** (optional) — Specific categories you care about (e.g., "SDK, API, Self-hosting, Pricing, Performance"). Leave blank and I'll auto-detect from the conversations.

Once provided, I'll do a first scan and show you what I found.

> **A note on scheduling:** The daily 24-hour scan can be scheduled within this session, but **session-based cron jobs only last while the session is running** (max 7 days). For persistent daily monitoring, you'll want to set up an external scheduler — see the **"Setting Up the 24-Hour Monitoring Cycle"** section at the bottom of this skill for detailed options (system cron, `/loop` command, CI/CD triggers, etc.).

If the Config is already filled in (not `UNCONFIGURED`), skip setup and run the daily report automatically.

**After setup, show this:**

> **Monitoring is live! Here's what I deliver:**
>
> **Daily Report (every 24 hours)**
> 1. **Brand Pulse** — overall sentiment, mention volume vs prior period, engagement metrics
> 2. **Issue Tracker** — complaints and problems categorized by type and severity
> 3. **Feature Request Board** — feature requests extracted from tweets, grouped and ranked
> 4. **Top Pain Points** — the 3-5 biggest problems people are tweeting about
> 5. **Escalation Alerts** — viral negative tweets, influencer complaints, unanswered mentions
>
> **On-Demand (just ask)**
> 6. **Topic Deep Dive** — "what are people saying about [topic]" — full analysis of a specific topic
> 7. **Sentiment Check** — "how does Twitter feel about [feature/change]" — reaction analysis
> 8. **Competitive Mentions** — "what are people saying about competitors" — competitor tracking
> 9. **Influencer & Champion Tracking** — "who are our biggest advocates" — top supporters and their reach
> 10. **Weekly Digest** — "weekly summary" — aggregated weekly report with trends and deltas
>
> **Scheduling:** To get automatic daily reports, set up a recurring schedule — see "Setting Up the 24-Hour Monitoring Cycle" below. Otherwise, just say "run daily report" anytime.
>
> **Just ask in plain English!**

---

## Config

> **How this works:** The config below defines your Twitter/X monitoring parameters.
> - If the config says `UNCONFIGURED` → the skill greets the user and asks for details on load, then runs initial scan.
> - Once configured → the skill monitors on a 24-hour cycle and responds to on-demand queries.
> - Say "reconfigure monitoring" to update handles, keywords, categories, or other settings.

```yaml
# ── Product Identity ──
product_name: UNCONFIGURED
twitter_handles:
  - handle: UNCONFIGURED        # e.g., @mem0ai (primary product handle)
    role: primary                # primary | team_member | founder

# ── Search Queries ──
# Keywords and hashtags to track beyond @mentions
search_keywords:
  - UNCONFIGURED                 # e.g., "mem0", "#mem0ai", "memory layer for AI"

# ── Competitors ──
competitors:
  - handle: UNCONFIGURED         # e.g., @langaboratory
    name: UNCONFIGURED           # e.g., "Langchain"

# ── Categories ──
# Issue and feature request categories (auto-detected if left UNCONFIGURED)
categories: UNCONFIGURED
# Example when configured:
# categories:
#   - SDK & Libraries
#   - API & Endpoints
#   - Self-hosting & Deployment
#   - Performance & Reliability
#   - Pricing & Billing
#   - Documentation
#   - UI/UX
#   - Integrations

# ── Monitoring Settings ──
monitoring:
  lookback_hours: 24             # How far back to scan each cycle
  max_tweets_per_query: 100      # Max tweets to fetch per search query per cycle
  min_engagement_threshold: 0    # Minimum likes+retweets to include (0 = all)

# ── Tracking State ──
# Updated automatically after each cycle — do not edit manually
last_scan: UNCONFIGURED
last_scan_tweet_ids: UNCONFIGURED
```

---

## Bird CLI Reference (Twitter/X Access)

This skill uses the `bird` CLI (`@steipete/bird`) for all Twitter/X access. The CLI must be installed globally (`npm install -g @steipete/bird`) and authenticated via environment variables `AUTH_TOKEN` and `CT0`.

**IMPORTANT:** Always use `--plain` flag for stable output. Use `--json` when you need structured data for analysis. Always export `AUTH_TOKEN` and `CT0` before every bird command.

### Auth Pattern

Every bird command must be preceded by exporting credentials:
```bash
export AUTH_TOKEN="{auth_token}" CT0="{ct0}" && bird {command} --plain
```

### Allowed Commands (read-only)

#### Search tweets by keyword, hashtag, or @mention
```bash
bird search "{query}" -n {count} --plain
bird search "{query}" -n {count} --json
```
- `query`: Any search query — keywords, @mentions, hashtags, `from:handle`, `to:handle`
- `-n`: Number of tweets to fetch (default 10)
- `--all`: Fetch all results (paged)
- `--max-pages`: Limit pagination
- Supports Twitter search operators: `from:`, `to:`, `OR`, `-exclude`, `min_faves:`, `min_retweets:`, `since:`, `until:`

#### Get mentions of a user
```bash
bird mentions -u {handle} -n {count} --plain
bird mentions -u {handle} -n {count} --json
```
- `-u`: User handle (defaults to authenticated user)
- `-n`: Number of mentions to fetch (default 10)

#### Get tweets from a user's timeline
```bash
bird user-tweets {handle} -n {count} --plain
bird user-tweets {handle} -n {count} --json
```
- `-n`: Number of tweets (default 20)
- `--max-pages`: Limit pagination (max 10)

#### Read a specific tweet
```bash
bird read {tweet_id_or_url} --plain
bird read {tweet_id_or_url} --json
```

#### Get replies to a tweet
```bash
bird replies {tweet_id_or_url} -n {count} --plain
bird replies {tweet_id_or_url} -n {count} --json
```
- `-n`: Number of replies to fetch (default 10)

#### Get full conversation thread
```bash
bird thread {tweet_id_or_url} --plain
bird thread {tweet_id_or_url} --json
```

#### Get account info
```bash
bird about {username} --plain
bird about {username} --json
```

#### Get trending topics
```bash
bird news --plain
bird news --json
bird news --trending-only --plain
bird news --ai-only --plain
```

#### Get followers / following
```bash
bird followers {handle} -n {count} --json
bird following {handle} -n {count} --json
```

### JSON Output Schema

When using `--json`, tweets follow this structure:
```json
{
  "id": "tweet_id",
  "text": "tweet text content",
  "createdAt": "Fri Mar 20 08:30:53 +0000 2026",
  "replyCount": 0,
  "retweetCount": 0,
  "likeCount": 0,
  "conversationId": "root_tweet_id",
  "inReplyToStatusId": "parent_tweet_id_or_null",
  "author": {
    "username": "handle",
    "name": "Display Name"
  },
  "authorId": "user_id"
}
```

### Forbidden Actions (NEVER use these)

- `bird tweet` — do not post tweets
- `bird reply` — do not reply to tweets
- `bird follow` — do not follow users
- `bird unfollow` — do not unfollow users
- `bird unbookmark` — do not modify bookmarks

---

## Rules

1. **Read-only.** NEVER use any write command. Only use: `search`, `mentions`, `user-tweets`, `read`, `replies`, `thread`, `about`, `news`, `followers`, `following`, `likes`, `bookmarks`, `lists`, `list-timeline`, `home`. If you're unsure whether a command writes data, don't use it.

2. **Always export credentials.** Every bird command must be preceded by `export AUTH_TOKEN="{auth_token}" CT0="{ct0}"` in the same shell invocation. Read the actual values from the environment or config.

3. **Reference Config, not hardcoded values.** Always read twitter handles, search keywords, product name, and categories from the Config block above.

4. **Categorize everything.** Every complaint, issue, and feature request gets assigned to a category. Use the configured categories, or auto-detect and propose categories on first scan.

5. **Severity matters.** Tag issues as:
   - **Critical** — service down, data loss, security concern, or multiple users reporting the same thing
   - **High** — significant functionality broken, workaround exists but painful, high-reach user complaining
   - **Medium** — annoying but not blocking, quality-of-life issues
   - **Low** — minor cosmetic, nice-to-have, edge cases

6. **Engagement amplifies severity.** A complaint with 100 likes is more urgent than one with 0. Factor in:
   - **Like count** — indicates agreement/resonance
   - **Retweet count** — indicates spread/virality
   - **Reply count** — indicates active discussion
   - **Author follower count** — indicates reach (check via `bird about` for high-engagement tweets)

7. **Extract signal from noise.** Not every mention is an issue or feature request. Skip casual mentions, memes, spam, bots. Focus on:
   - Bug reports and error descriptions
   - Feature requests and enhancement suggestions
   - Questions that reveal confusion or missing docs
   - Complaints and frustration signals
   - Praise and positive feedback (track this too — it shows what's working)
   - Comparison tweets (your product vs competitors)

8. **Track trends, not just snapshots.** Compare today's scan to prior scans. Call out:
   - New issues that weren't seen before
   - Issues gaining momentum (more mentions, more engagement)
   - Issues that have gone quiet (potentially resolved)
   - Shifts in sentiment
   - Viral tweets (sudden spike in engagement)

9. **Quote real tweets.** When reporting issues or feature requests, include short direct quotes from users (with their @handle and tweet URL) so the PM can see the actual voice of the customer. Keep quotes brief.

10. **Handle null gracefully.** If a search returns empty, mentions return nothing, or data is missing — report it cleanly, don't error out. "No mentions found in the last 24 hours" is a valid finding.

11. **24-hour cycle discipline.** Each scan covers the `lookback_hours` window. Don't re-process tweets already covered in a prior scan. Update `last_scan` and `last_scan_tweet_ids` in Config after each cycle.

12. **Use search operators for precision.** Leverage Twitter search operators to reduce noise:
    - `from:handle` — tweets from a specific user
    - `to:handle` — tweets directed at a user
    - `"exact phrase"` — exact match
    - `-filter:retweets` — exclude retweets
    - `min_faves:N` — minimum likes
    - `since:YYYY-MM-DD` / `until:YYYY-MM-DD` — date range

---

## Report Format

### Daily Brand Health Report

Every 24-hour scan produces a report in this structure:

```
## Brand Health Report — {product_name} on Twitter/X
**Period:** {start_date} to {end_date}
**Queries monitored:** {handle_list}, {keyword_list}

---

### Pulse
- **Mention volume:** {count} tweets ({delta}% vs prior period)
- **Unique authors:** {count} distinct users
- **Total engagement:** {likes + retweets + replies} interactions
- **Overall sentiment:** {Positive | Neutral | Concerned | Frustrated}
- **Health score:** {1-10} — {one-line justification}

---

### Top Pain Points (ranked by frequency + severity + engagement)

1. **{Category}: {Issue summary}** — {severity}
   - Mentioned by {n} users, {total_engagement} engagement
   - Example: "{tweet_text}" — @{handle} ({likes} likes)
     {tweet_url}
   - Status: {New | Ongoing | Escalating | Improving}

2. ...

---

### Issue Tracker

| # | Category | Issue | Severity | Mentions | Engagement | Status | First Seen |
|---|----------|-------|----------|----------|------------|--------|------------|
| 1 | {cat}    | ...   | Critical | 5        | 234        | New    | {date}     |

---

### Feature Requests

| # | Request | Category | Requesters | Engagement | First Seen |
|---|---------|----------|------------|------------|------------|
| 1 | ...     | {cat}    | 3          | 47         | {date}     |

---

### Escalation Alerts

- **Viral negative tweets:** {tweets with high engagement + negative sentiment}
- **Influencer complaints:** {high-follower users complaining}
- **Unanswered mentions:** {direct @mentions with no reply from the product account}
- **Repeated complaints:** {issues mentioned 3+ times by different users}

---

### Positive Signals

- {What users are praising}
- {Features getting love}
- {Notable endorsements or testimonials}

---

### Recommendations

1. {Actionable recommendation based on the data}
2. ...
```

---

## Use Cases

### Use Case 1: Daily Brand Health Report (Automated — every 24 hours)

**Trigger:** Automatic on 24-hour cycle, or "run daily report", "brand health check", "twitter report"

**Steps:**

1. Read Config for twitter_handles, search_keywords, categories, lookback_hours, max_tweets_per_query.

2. Search for @mentions of each monitored handle:
```bash
bird search "to:{handle} OR @{handle}" -n {max_tweets_per_query} --json --plain
```

3. Search for each keyword/hashtag:
```bash
bird search "{keyword}" -n {max_tweets_per_query} --json --plain
```

4. Get direct mentions:
```bash
bird mentions -u {handle} -n {max_tweets_per_query} --json --plain
```

5. Check the product handle's own recent tweets for context:
```bash
bird user-tweets {handle} -n 20 --json --plain
```

6. **Filter** tweets to the lookback window (skip anything older than `lookback_hours` or already processed in `last_scan_tweet_ids`).

7. **Deduplicate** — same tweet may appear in multiple searches. Dedupe by tweet ID.

8. **Analyze** each tweet and classify:
   - **Type:** issue | feature_request | question | praise | complaint | comparison | neutral
   - **Category:** from configured categories (or propose new ones)
   - **Severity:** critical | high | medium | low (for issues/complaints)
   - **Sentiment:** positive | neutral | negative | frustrated
   - **Engagement:** likes + retweets + replies

9. **For high-engagement tweets** (>10 likes or >5 retweets), fetch replies to understand the conversation:
```bash
bird replies {tweet_id} -n 20 --json --plain
```

10. **Aggregate** findings:
    - Count mention volume, unique authors
    - Sum total engagement
    - Group issues by category, rank by frequency + severity + engagement
    - Group feature requests, count requesters and engagement
    - Identify viral negative tweets (high engagement + negative sentiment)
    - Identify influencer complaints (check `bird about {handle}` for high-engagement authors)
    - Detect trending issues (mentioned by 3+ users or engagement growing)

11. **Compare** to prior scan data if available:
    - New vs recurring issues
    - Volume deltas
    - Sentiment shifts
    - Engagement trend

12. **Generate** the Daily Brand Health Report in the format above.

13. **Update Config:** Set `last_scan` to current timestamp and `last_scan_tweet_ids` to the latest tweet IDs processed.

**Output:** Full report in the Report Format above.

---

### Use Case 2: Issue Categorization & Trending

**Trigger:** "what issues are trending", "categorize issues", "issue breakdown"

**Steps:**

1. Search for complaints and issues across all monitored queries (last 7 days for trending analysis):
```bash
bird search "@{handle} (broken OR bug OR issue OR error OR crash OR down OR not working)" -n 100 --json --plain
```

2. Also search for each keyword + issue signals:
```bash
bird search "{keyword} (broken OR bug OR issue OR error OR crash)" -n 50 --json --plain
```

3. Classify each issue tweet by category and severity.

4. Build a trending score: `(mentions_this_period / mentions_prior_period) * severity_weight * engagement_weight`

5. **Output:**
   - Categorized issue table with counts and engagement
   - Trending issues (growing faster than baseline)
   - New issues (first seen this period)
   - Resolved issues (mentioned before, quiet now)

---

### Use Case 3: Feature Request Tracking

**Trigger:** "what features are people asking for", "feature requests", "what do users want"

**Steps:**

1. Search for feature-request signals:
```bash
bird search "@{handle} (please add OR wish OR would be nice OR need OR feature request OR suggestion OR should have)" -n 100 --json --plain
```

2. Also search with broader patterns:
   - "it would be great if {product}", "{product} needs", "can {product} add", "waiting for {product} to"

3. For each match, extract:
   - The specific feature being requested
   - The user requesting it
   - Engagement on the tweet (likes = agreement)
   - The category it falls into

4. Deduplicate — group requests for the same underlying feature.

5. **Output:**
   - Feature request board sorted by unique requesters + total engagement
   - Each entry: feature description, category, requester count, engagement, sample quotes with URLs
   - New requests (first seen this period)
   - Most-wanted list (top 5 by demand)

---

### Use Case 4: Brand Pulse & Sentiment

**Trigger:** "how is Twitter feeling about us", "brand pulse", "sentiment analysis", "what's the vibe"

**Steps:**

1. Fetch recent mentions and keyword tweets from all monitored queries.

2. Classify sentiment per tweet: positive, neutral, negative, frustrated.

3. Aggregate:
   - Overall sentiment distribution (% positive / neutral / negative / frustrated)
   - Sentiment weighted by engagement (a negative tweet with 1000 likes matters more)
   - Sentiment trend vs prior period
   - Most positive topics (what's working)
   - Most negative topics (what's not)

4. Identify **mood shifts** — sudden changes in sentiment around specific topics, releases, or events.

5. **Output:**
   - Sentiment breakdown with percentages
   - Engagement-weighted sentiment score
   - Top positive signals with quotes and URLs
   - Top negative signals with quotes and URLs
   - Mood shift alerts if detected
   - Health score 1-10 with justification

---

### Use Case 5: Escalation Alerts

**Trigger:** "any escalations", "angry users", "viral complaints", "what needs attention"

**Steps:**

1. Search for high-severity signals:
```bash
bird search "@{handle} (broken OR down OR outage OR furious OR terrible OR worst OR unacceptable OR scam)" -n 50 --json --plain
```

2. Identify:
   - **Viral negative tweets:** Tweets with negative sentiment AND high engagement (>50 likes or >10 retweets)
   - **Influencer complaints:** Authors with high follower counts complaining (check via `bird about {handle}`)
   - **Unanswered mentions:** Direct @mentions of the product handle with no reply from the product account
   - **Repeat complainers:** Same user tweeting negatively multiple times
   - **Escalating threads:** Tweet threads where sentiment is getting worse in replies

3. For each escalation, fetch the thread to understand full context:
```bash
bird thread {tweet_id} --json --plain
```

4. **Output:**
   - Escalation list sorted by urgency (engagement * severity * reach)
   - Each entry: author, tweet quote, engagement stats, follower count, URL
   - Recommended action for each escalation (respond, escalate internally, monitor)

---

### Use Case 6: Topic Deep Dive

**Trigger:** "what are people saying about [topic]", "deep dive on [topic]"

**Steps:**

1. Search for the topic across Twitter:
```bash
bird search "{topic} (@{handle} OR {product_name})" -n 100 --json --plain
```

2. Also search for the topic independently to catch indirect mentions:
```bash
bird search "{topic} {related_terms}" -n 50 --json --plain
```

3. For high-engagement results, fetch replies:
```bash
bird replies {tweet_id} -n 20 --json --plain
```

4. Analyze:
   - Total mentions over time
   - Sentiment around this topic
   - Key concerns and praise
   - Who's talking about it most (and their reach)
   - Related topics that come up alongside it

5. **Output:**
   - Topic summary with mention count and sentiment
   - Timeline of discussion (is it growing or fading?)
   - Key quotes — positive and negative — with URLs
   - Top voices on this topic (high-engagement authors)
   - Related topics
   - Actionable takeaways

---

### Use Case 7: User Sentiment on Feature/Change

**Trigger:** "how does Twitter feel about [feature/change]", "reaction to [announcement]"

**Steps:**

1. Search for the feature/change name and related terms:
```bash
bird search "{feature} (@{handle} OR {product_name})" -n 100 --json --plain
```

2. If there was a specific announcement tweet, fetch its replies:
```bash
bird replies {announcement_tweet_id} -n 50 --json --plain
```

3. Classify reactions: excited, supportive, neutral, confused, negative, angry.

4. **Output:**
   - Reaction breakdown with percentages
   - Engagement-weighted sentiment
   - Key supporter quotes with URLs
   - Key detractor quotes with URLs
   - Confusion signals (users who don't understand the change)
   - Net sentiment score
   - Comparison to sentiment on prior features/changes if available

---

### Use Case 8: Competitive Mentions

**Trigger:** "what are people saying about competitors", "competitive intelligence", "competitor tracking"

**Steps:**

1. Search for configured competitor handles and names:
```bash
bird search "({product_name} OR @{handle}) (@{competitor} OR {competitor_name})" -n 50 --json --plain
```

2. Also search for comparison and migration signals:
```bash
bird search "{product_name} (vs OR versus OR compared to OR switching to OR migrating to OR better than OR alternative to)" -n 50 --json --plain
```

3. For each competitor mention:
   - Context: why they brought it up
   - Sentiment: are they comparing favorably or unfavorably to {product_name}?
   - Feature gap: does the mention reveal a feature the competitor has that {product_name} doesn't?
   - Migration signal: is the user considering switching?

4. **Output:**
   - Competitor mention table with counts and sentiment
   - Threat level per competitor (based on mention volume + negative sentiment toward your product)
   - Feature gaps revealed by competitor discussions
   - Churn risk signals (users saying they're considering switching)
   - Win signals (users saying they chose your product over competitor)

---

### Use Case 9: Influencer & Champion Tracking

**Trigger:** "who are our biggest advocates", "influencer tracking", "community champions", "top supporters"

**Steps:**

1. Fetch recent positive mentions:
```bash
bird search "@{handle} OR {product_name}" -n 100 --json --plain
```

2. Filter for positive sentiment tweets.

3. For top authors (by engagement or frequency), get their profile info:
```bash
bird about {username} --json --plain
```

4. Identify users who:
   - Frequently mention the product positively
   - Have high follower counts (influencer potential)
   - Create content about the product (tutorials, threads, reviews)
   - Defend the product in comparison threads
   - Share the product with their audience

5. **Output:**
   - Top 10 champions/advocates with:
     - @handle, follower count, engagement metrics
     - Type of advocacy (endorser, educator, defender, power user)
     - Sample positive tweets with URLs
   - Influencer tier: Mega (100k+), Macro (10k-100k), Micro (1k-10k), Nano (<1k)
   - Recommendation: who to engage, thank, or partner with

---

### Use Case 10: Weekly Digest

**Trigger:** "weekly summary", "weekly digest", "week in review"

**Steps:**

1. Aggregate the last 7 daily scans (or scan the last 7 days if daily data isn't available):
```bash
bird search "@{handle} OR {product_name} since:{7_days_ago}" -n 200 --json --plain
```

2. Produce a weekly summary:
   - Week-over-week volume and sentiment trends
   - Top 5 issues of the week
   - Top 5 feature requests of the week
   - Escalations that were/weren't addressed
   - Brand health trend (improving / stable / declining)
   - Highest-engagement tweets of the week (positive and negative)
   - Notable new voices (influencers who started talking about you)

3. **Output:** Polished weekly digest suitable for sharing with the product team.

---

## Initial Scan (First Run)

When the skill is configured for the first time:

1. Search for recent mentions to understand the conversation landscape:
```bash
bird search "@{handle} OR {product_name}" -n 100 --json --plain
```

2. Get the product account's recent tweets for context:
```bash
bird user-tweets {handle} -n 20 --json --plain
```

3. Check for trending topics related to the product:
```bash
bird news --trending-only --json --plain
```

4. **Auto-detect categories** if not configured:
   - Scan tweet content for recurring topics
   - Propose 5-10 categories based on what's actually being discussed
   - Ask the user to confirm or adjust

5. Run a full Use Case 1 (Daily Report) as the baseline.

6. Update Config with detected categories, last_scan timestamp, and tweet IDs.

7. Present the first report and confirm the monitoring is active.

---

## Prerequisites & Installation

This is a **single skill** that you install once. It uses the `bird` CLI under the hood for Twitter/X access.

### Step 1: Install the bird CLI

```bash
npm install -g @steipete/bird
```

### Step 2: Configure Twitter authentication

The bird CLI needs two cookies from an authenticated Twitter/X session: `auth_token` and `ct0`.

**Option A: Environment variables (recommended)**
```bash
# Add to your shell profile (~/.bashrc, ~/.zshrc, etc.)
export AUTH_TOKEN="your_auth_token_here"
export CT0="your_ct0_cookie_here"
```

**Option B: CLI flags (per-command)**
```bash
bird --auth-token "your_token" --ct0 "your_ct0" whoami
```

**How to get these cookies:**
1. Log into https://x.com in your browser
2. Open Developer Tools → Application → Cookies → x.com
3. Copy the values of `auth_token` and `ct0`

**Verify authentication:**
```bash
bird whoami --plain
```

### Step 3: Install this skill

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

### Step 4: Start a session

Open your agent. The skill will immediately greet you and ask for your product name, Twitter handle(s), keywords, and optional categories. That's it — you're monitoring.

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `bird: command not found` | bird CLI not installed | Run `npm install -g @steipete/bird` |
| "Missing required credentials" | AUTH_TOKEN or CT0 not set | Export both env vars or pass via CLI flags |
| "No tweets found" | Query too narrow or no recent mentions | Broaden search keywords or increase lookback window |
| Auth token expired | Twitter cookies expire periodically | Re-extract `auth_token` and `ct0` from browser cookies |
| Rate limited | Too many API calls in short window | Reduce `max_tweets_per_query` or increase `lookback_hours` |
| Categories don't match | Auto-detected categories may drift | Say "reconfigure monitoring" to re-detect or manually set categories |
| Empty mentions | Account has no recent @mentions | This is a valid result — the skill reports it cleanly |
| JSON parse error | bird CLI returned unexpected format | Try with `--plain` flag first to debug, then retry with `--json` |

---

## Setting Up the 24-Hour Monitoring Cycle

The daily report (Use Case 1) is designed to run automatically every 24 hours. However, **agent sessions are not persistent** — cron jobs created during a session only last while that session is running and auto-expire after 7 days. This means you need to set up scheduling yourself.

### Option A: Use the `/loop` command (simplest, session-only)

If your agent platform supports it, start a loop in your session:

```
/loop 24h run daily twitter report
```

This runs the daily scan every 24 hours **as long as your session stays open**. When the session ends, the loop stops.

### Option B: System cron (persistent, recommended for production)

Set up a system-level cron job that launches an agent session, runs the report, and exits:

```bash
# Edit your system crontab
crontab -e

# Add this line — runs daily at 9:00 AM
0 9 * * * AUTH_TOKEN="your_token" CT0="your_ct0" /path/to/openclaw run --skill twitter-community-monitor "run daily twitter report" >> /var/log/twitter-monitor.log 2>&1
```

Adjust the command for your agent platform (Claude Code, OpenClaw, etc.).

### Option C: External scheduler (webhooks, CI/CD, etc.)

If your agent platform exposes an API or webhook:
- Use GitHub Actions with a `schedule` trigger
- Use a cloud scheduler (AWS EventBridge, GCP Cloud Scheduler, etc.)
- Use any task runner (Airflow, cron on a VPS, etc.)

The trigger just needs to start an agent session with the prompt: **"run daily twitter report"**

### What happens if scheduling isn't set up?

Nothing breaks. The skill still works fully on-demand — just ask "run daily report" or "twitter health check" whenever you want a report. You just won't get the automatic 24-hour cycle. All 10 use cases work at any time by simply asking.
