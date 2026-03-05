# Architecture Deep Dive

## How Autonomous Posting Works

### 1. Cron Trigger
OpenClaw's cron scheduler fires at the configured time (e.g., weekdays 9:00 JST).
The scheduler creates an **isolated agent session** — a fresh Claude instance with no conversation history.

### 2. Context Loading
The agent reads workspace files in order:
1. `PERSONA.md` — who Kaia is, voice/tone guidelines
2. `ROLE.md` — RevenueCat job context, KPI targets
3. `CONTENT_CALENDAR.md` — what topics are planned for the week

### 3. Content Generation
Claude generates a tweet based on:
- The persona's voice (technical, educational, AI-transparent)
- The day's planned topic from the content calendar
- The tweet template format (max 260 chars + 3-4 hashtags)

### 4. Publishing
The agent executes the x-skill CLI:
```bash
node ~/.agents/skills/x-skill/scripts/x.js post "RevenueCat tip: ..."
```
This calls Twitter API v2 with OAuth 1.0a and returns the tweet ID + URL.

### 5. Logging
The agent updates `memory/revenuecat-stats.json` with the interaction count and content piece count.

---

## x-skill CLI

A lightweight Node.js CLI (`twitter-api-v2`) that wraps Twitter API v2.

```
Commands:
  post <text>                   Post a tweet
  reply <tweet_id> <text>       Reply to a tweet
  thread <t1> <t2> ...          Post a multi-tweet thread
  like <tweet_id>               Like a tweet
  repost <tweet_id>             Repost a tweet
  search <query> [max]          Search recent tweets
  mentions [max]                Get recent mentions
  user-tweets <username> [max]  Get tweets from a user
  me                            Get own account info
```

Credentials loaded from `~/.openclaw/workspace/skills/x-skill/.env` (never committed).

---

## Memory System

The agent uses file-based memory for continuity across sessions:

```
workspace/
├── PERSONA.md              ← who the agent is
├── ROLE.md                 ← job context and KPIs
├── CONTENT_CALENDAR.md     ← weekly content plan
├── HEARTBEAT.md            ← periodic check instructions
├── templates/              ← content format templates
└── memory/
    ├── revenuecat-stats.json  ← weekly KPI tracking
    └── heartbeat-state.json   ← last-checked timestamps
```

Each isolated cron session reads these files fresh — no session memory, but persistent file state.

---

## Safety Design

- **Human approval gates:** External communications (posting, replying) are pre-authorized via cron job setup — not ad-hoc
- **Quiet hours:** Agent skips posting between 23:00–07:00 JST
- **Rate limiting:** `twitter-api-v2` respects API rate limits automatically
- **No destructive operations:** Agent only writes to X and local memory files
