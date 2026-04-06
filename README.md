# LoyaltyIQ

> **All your rewards. One honest advisor.**

An AI-powered rewards intelligence platform that tells you the truth about your points — including when they're not worth using.

---

## What It Does

LoyaltyIQ is a cloud-native, AI-first platform that:
- Tracks balances across 500+ loyalty programs
- Calculates real cash value of your points (cents per point)
- Detects bonus events and expiry alerts in real time
- Optimises cross-program redemption paths using AI
- Answers questions via conversational AI (powered by Claude)

---

## Project Structure

```
loyaltyiq/
├── frontend/               # React web app + React Native mobile
│   ├── public/             # Static assets (incl. research dashboard)
│   └── src/                # React components, pages, hooks
├── services/
│   ├── scraper/            # Playwright + BeautifulSoup data ingestion
│   ├── email-parser/       # OAuth email parsing (Gmail/Outlook)
│   ├── valuation-engine/   # CPP calculation + sweet spot finder
│   ├── deal-detector/      # Bonus event + expiry detection
│   ├── llm-orchestrator/   # Claude API integration + tool use
│   └── alert-engine/       # Push, email (SendGrid), SMS (Twilio)
├── api-gateway/            # JWT auth, rate limiting, routing (Kong/Node.js)
├── infra/
│   ├── kubernetes/         # GKE deployment configs
│   └── github-actions/     # CI/CD workflows
├── docs/                   # Architecture, blueprint, UI/UX, security docs
└── .github/
    └── workflows/          # GitHub Actions pipelines
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| AI / LLM | Claude (Anthropic) |
| Frontend | React, React Native |
| Backend | Node.js, Python |
| Scraping | Playwright, BeautifulSoup |
| Databases | PostgreSQL, MongoDB, TimescaleDB, Redis |
| Message Queue | Apache Kafka |
| Infrastructure | Kubernetes (GKE), Cloudflare CDN |
| CI/CD | GitHub Actions + ArgoCD |
| Notifications | Firebase FCM, SendGrid, Twilio |

---

## Market

- **Phase 1:** South Africa (20 programs at launch)
- **Phase 2:** United Kingdom (Avios, Nectar, Tesco, Virgin Red)
- **Phase 3:** Scandinavia + Global programs

---

## Tiers

| Feature | Free | Pro (R149/mo) | Premium (R349/mo) |
|---|---|---|---|
| Programs | 10 | All | All |
| AI Chat | 10/mo | Unlimited | Unlimited |
| Deal Alerts | Weekly | Real-time | Real-time + SMS |
| Optimiser | Single | Full portfolio | Full + projections |

---

## Docs

See `/docs` for full foundation documents:
- `DOC-001` Architecture
- `DOC-002` Product Blueprint
- `DOC-003` UI/UX Design
- `DOC-004` Security & Compliance

---

## Research Dashboard

Live research dashboard available at: `frontend/public/loyaltyiq_research_dashboardv2.html`

Or via GitHub Pages once enabled in repo settings.

---

*LoyaltyIQ — March 2026 | Confidential*
