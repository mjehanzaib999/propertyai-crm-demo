# Tenant Retention Radar

**Project:** PropertyAI CRM · **[Live demo →](https://propertyai.kognio.ai)**

## The use case
Turnover is the single biggest cost in residential property management — a lost renewal means vacancy, make-ready, and re-leasing spend. Managers rarely know *which* tenants are drifting toward non-renewal until they've already given notice. The Retention Radar surfaces that risk early, with the reasons and a next step.

## How the AI works
The backend gathers per-tenant retention signals from the database — outstanding balance versus rent, months behind, days to lease-end, open and lifetime maintenance volume, and applied late fees — and sends the batch to Claude (via OpenRouter) with instructions to return **strictly structured JSON**: a 0-100 churn score, a low/medium/high band, 2-3 grounded reason bullets, and one recommended intervention per tenant. The response is parsed, clamped, and validated. If the model key is absent or the output can't be parsed, a transparent heuristic scorer fills in so the page always renders.

## What you get
- Every active tenant scored 0-100 for non-renewal / churn risk, ranked highest first
- A low / medium / high risk band per tenant
- 2-3 concrete reasons tied to the actual signals (e.g. "owes 2 months of rent", "lease ends in 30 days")
- One recommended retention action per tenant (call and offer a payment plan, send an early renewal offer, etc.)
- A `source` flag showing whether scores came from the model or the heuristic fallback

## Try it live
1. Open the **Retention Radar** screen in the [demo](https://propertyai.kognio.ai).
2. The list loads pre-scored; scan the **high** band at the top.
3. Click a tenant's recommended action to draft the outreach message from the same screen.

## Under the hood
- **Endpoint:** `POST /api/ai/retention` — returns `{ tenants: [...], source, count, generated_at }`.
- **Data sources:** tenants, maintenance requests (open + total per tenant), late fees (per tenant) — joined into one signal object per tenant.
- **Notable tech:** structured-JSON output with defensive parsing (tolerates stray prose or code fences), score clamping and band coercion, and a fully transparent heuristic fallback so the feature degrades gracefully without a key.
