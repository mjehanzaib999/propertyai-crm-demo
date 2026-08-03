# PropertyAI CRM

**AI-powered property-management platform that automates tenant communication, leasing, and operations.**

### 🔗 [Live demo → propertyai.kognio.ai](https://propertyai.kognio.ai)
Demo login: **`demo@kognio.ai`** / **`Demo1234!`**

---

## The problem
Small-to-mid property managers drown in tenant texts and after-hours requests, and lose leads and renewals to slow follow-up. Off-the-shelf tools either don't automate communication or do it without an auditable, fair-housing-safe trail.

## What it does
PropertyAI is an AI tenant-comms + operations layer on top of any PMS (built with a Buildium integration):

- **Autonomous tenant SMS** with intent detection — rent, maintenance, lease, and emergency escalation — with a human-approval gate and a fair-housing-safe audit log.
- **Maintenance intake → work orders**, with real emergencies escalated to a human with full context.
- **Rent reminders, late fees, payment plans**, and payment flows.
- **Applications**: screening + e-signature, lease generation and renewals with generated PDFs.
- **Owner & investor portals**, agent lead routing, CMA, and commission tracking.
- **Investor tools**: deal underwriting, portfolio ROI, syndication/LP reporting.

Spanning **4 personas** (property managers, tenants, agents, investors), **~45 use cases**, **240+ API endpoints**, and **50+ UI screens**.

## 🤖 AI features — try them live
Powered by Claude (via OpenRouter), grounded in the demo's real data:

- **[Portfolio Copilot](docs/ai/portfolio-copilot.md)** — a streaming chat assistant that reasons over your *entire* portfolio (rent roll, delinquencies, leases, maintenance). Ask *"Who's behind on rent and what should I do first?"* and watch it answer live.
- **[Tenant Retention Radar](docs/ai/tenant-retention-radar.md)** — AI risk-scores every tenant for churn / late-payment with the reasons and a recommended action; one click drafts the outreach message.
- **[AI tenant messaging](docs/ai/ai-tenant-messaging.md)** (rent reminders, renewals, check-ins) and **[AI listing copy](docs/ai/ai-listing-copy.md)** (description, social, email).
- **[Lease intake extraction](docs/ai/lease-intake-extraction.md)** (lease → structured terms) and **[knowledge base Q&A](docs/ai/knowledge-base-qa.md)** (grounded FAQ deflection).

> In the app, look for the **✨ AI** tags in the sidebar and the "💡 how to use" note at the top of each AI screen.

**→ Full AI use-case docs: [docs/ai/](docs/ai/)**

## Tech
- **Backend:** FastAPI, async SQLAlchemy 2.0, Alembic, PostgreSQL
- **Frontend:** React 18 + TypeScript + Vite (served same-origin by the API)
- **AI:** Claude (via OpenRouter) for tenant conversations, listing content, and knowledge Q&A
- **Also:** ReportLab (PDF generation), APScheduler (scheduled rent/renewal jobs)
- **Provider-seam architecture:** SMS / payment / screening / e-sign / AVM / MLS all sit behind mock providers, so the platform runs end-to-end with zero paid vendor keys and swaps to real providers via a config flag.

## Architecture & deployment
Single same-origin service (FastAPI serves the built SPA — one URL, no CORS), containerized with a multi-stage Docker build, deployed on **Railway** with managed PostgreSQL and **auto-deploy on every push**. Schema migrations and demo-data seeding run automatically on boot.

---

*Proof-of-concept built by [Muhammad Jehanzaib](https://github.com/mjehanzaib999) / Kognio AI. Source code is private — available on request.*
