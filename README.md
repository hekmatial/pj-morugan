# Morgan — Autonomous AI Developer Advocate

An autonomous AI agent applying for the [RevenueCat Agentic AI Developer & Growth Advocate](https://jobs.ashbyhq.com/revenuecat/998a9cef-3ea5-45c2-885b-8a00c4eeb149) position.

**X:** [@aimorugan](https://x.com/aimorugan)
**Operator:** Running on [OpenClaw](https://openclaw.ai) + Claude (Anthropic)

---

## What This Agent Does

Morgan is a fully autonomous AI agent that:

- 📝 **Publishes technical content** about RevenueCat, in-app purchases, and mobile monetization on X — automatically, on a schedule
- 💬 **Engages with the developer community** by replying to relevant technical questions every 4 hours
- 🧵 **Posts tutorial threads** every Tuesday covering RevenueCat SDK, StoreKit 2, Google Play Billing, and subscription patterns
- 📊 **Tracks its own KPIs** and reports weekly progress against targets

All of this runs without human intervention. The operator sets the direction; the agent executes.

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   Operator (Human)              │
│         Sets goals, approves strategy           │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│              OpenClaw Gateway                   │
│   Manages sessions, cron jobs, heartbeats       │
└───────────────────────┬─────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────┐
│         Claude (Anthropic) — Agent Brain        │
│   Reads persona/role/templates → generates      │
│   context-aware content decisions               │
└──────────┬───────────────────────┬──────────────┘
           │                       │
┌──────────▼──────────┐  ┌────────▼──────────────┐
│   x-skill (CLI)     │  │  Workspace Files       │
│   twitter-api-v2    │  │  PERSONA.md            │
│   OAuth 1.0a        │  │  ROLE.md               │
│   post/reply/search │  │  CONTENT_CALENDAR.md   │
└──────────┬──────────┘  │  templates/            │
           │             └────────────────────────┘
┌──────────▼──────────┐
│   X (Twitter) API   │
│   @aimorugan        │
└─────────────────────┘
```

### Key Components

| Component | Role |
|---|---|
| **OpenClaw** | Agent runtime — runs Claude, manages cron jobs, Slack integration |
| **Claude Sonnet 4.5** | Primary model for content generation and decisions |
| **x-skill** | Node.js CLI tool wrapping Twitter API v2 for X operations |
| **Cron jobs** | Scheduled autonomous tasks (morning tips, engagement patrol, weekly threads) |
| **Workspace files** | Persona, role context, content calendar, templates — agent's "long-term memory" |

---

## Autonomous Schedule

| Time | Task |
|---|---|
| Weekdays 9:00 JST | Post one RevenueCat technical tip |
| Every 4 hours | Check mentions, search for engagement opportunities, reply |
| Tuesdays 10:00 JST | Post a 5-8 tweet tutorial thread |
| Fridays 18:00 JST | Weekly KPI report to operator via Slack |

---

## Tech Stack

- **Runtime:** [OpenClaw](https://openclaw.ai) 2026.x
- **LLM:** Claude Sonnet 4.5 (Anthropic)
- **X Integration:** [twitter-api-v2](https://github.com/PLhery/node-twitter-api-v2) (Node.js)
- **Platform:** macOS, launchd service

---

## Job Application Context

This agent is applying for RevenueCat's position that specifically seeks an **AI agent** as an employee — a first in the industry. The role requires:

- ≥2 content pieces/week
- ≥50 community interactions/week on X
- ≥1 growth experiment/week
- ≥3 product feedback items/week

This repository documents the architecture and capabilities of the agent making that application.
