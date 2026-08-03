# Portfolio Copilot

**Project:** PropertyAI CRM · **[Live demo →](https://propertyai.kognio.ai)**

## The use case
A property manager running ~75 units can't hold the whole portfolio in their head — who's behind on rent, which leases expire this month, what maintenance is on fire. Getting a straight answer usually means pulling three reports and doing the math by hand. The Copilot answers that in one sentence, grounded in live data.

## How the AI works
On every question the backend assembles a fresh, factual **snapshot** of the portfolio straight from the database — occupancy, rent roll, collection rate, top delinquencies, leases expiring in the next 60 days, urgent maintenance, turnovers, and per-property rollups — and injects it into the system prompt as authoritative context. Claude (via OpenRouter) then reasons over those real numbers and streams the answer back token-by-token over Server-Sent Events. Because the model is told to treat only the snapshot as fact, it quotes real names, units, and dollar amounts instead of inventing them.

## What you get
- Live, streaming answers to plain-English operational questions
- Prioritized action plans ranked by financial impact and urgency
- Ready-to-send outreach drafts (rent reminders, renewal offers) tied to real tenants and balances
- Light arithmetic on the snapshot (totals, rates, days behind)
- A transparent snapshot endpoint so you can see exactly what the AI was given

## Try it live
1. Log in to the [demo](https://propertyai.kognio.ai) and open the **Portfolio Copilot** (look for the ✨ AI tag in the sidebar).
2. Ask: *"Who's behind on rent and what should I do first?"*
3. Follow up with: *"Draft a firm but friendly reminder for the top three."*

## Under the hood
- **Endpoints:** `POST /api/ai/copilot` (SSE stream of `data: {"delta": "..."}`, ending `data: [DONE]`), `GET /api/ai/copilot/snapshot`, `GET /api/ai/status`.
- **Data sources:** tenants (rent, balance, lease dates, status), maintenance requests, turnovers, late fees — aggregated live per request.
- **Notable tech:** SSE token streaming with proxy buffering disabled; a dedicated DB session held open for the stream's lifetime; the chat is bounded to recent turns to cap payload size. Falls back to a clear "not configured" message when no model key is set — the real snapshot still loads.
