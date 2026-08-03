# Lease Intake Extraction

**Project:** PropertyAI CRM · **[Live demo →](https://propertyai.kognio.ai)**

## The use case
Onboarding a tenant means keying lease terms — rent, deposit, start/end dates, escalation, notice period, late-fee policy — out of a PDF and into the system by hand. It's slow and error-prone, and mistakes ripple into billing and renewals. This feature reads an uploaded lease and pulls the key terms into a reviewable, structured record.

## How the AI works
An uploaded lease is stored as a document and run through the abstraction service, which extracts structured terms and returns them with a **confidence score** driven by how many core fields were found. The extractor sits behind a **provider seam**: the default provider does deterministic best-effort parsing over the lease text so the flow runs with zero external dependencies and repeats exactly in demos, and a document-AI provider (Textract / an LLM via OpenRouter) drops in behind the same `extract()` interface for production-grade parsing. Nothing is written to the tenant until a human confirms — extraction proposes, a person approves.

## What you get
- Structured lease terms: tenant/property/unit, rent, deposit, lease start & end, escalation %, renewal notice days, late-fee policy
- A confidence score that rises with the number of core fields found
- A reviewable draft record (status `extracted`) — nothing touches the tenant until confirmed
- One-click confirm that writes the terms onto the tenant (creating the tenant if none is linked)

## Try it live
1. Open **Lease Abstractions** in the [demo](https://propertyai.kognio.ai).
2. Upload / paste a lease's text and run extraction — review the pulled terms and confidence.
3. Hit **Confirm** to apply the terms to the tenant record.

## Under the hood
- **Endpoints:** `POST /api/lease-abstractions/upload` (store + extract), `POST /api/lease-abstractions/{id}/confirm` (apply to tenant).
- **Data sources:** the uploaded lease text; results persisted as a `LeaseAbstraction` with the raw extraction retained for audit.
- **Notable tech:** provider-seam architecture (`ABSTRACTION_PROVIDER`) — a deterministic parser ships by default, with a Textract/LLM provider slotting in behind the same interface. Human-in-the-loop confirm gate; confidence scoring; extract flushes (no commit) so drafts stay reviewable before they're applied.
