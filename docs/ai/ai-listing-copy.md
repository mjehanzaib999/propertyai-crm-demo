# AI Listing Copy

**Project:** PropertyAI CRM · **[Live demo →](https://propertyai.kognio.ai)**

## The use case
Agents lose hours turning raw listing facts into polished marketing copy — and then rewriting it for each channel. A new listing needs an MLS-style description, a punchy social caption, and an email blurb, all consistent and on-brand. This feature generates all three from the listing's structured facts in one step.

## How the AI works
When a listing is created or its facts change, the content generator reads its structured attributes — address, property type, beds/baths, square footage, year built, price, and feature list — and composes three channel-tailored pieces of copy. Today the generator runs behind a **provider seam**: the default provider produces deterministic, template-driven copy so demo output is stable and repeatable, and an LLM provider (Claude via OpenRouter) slots in behind the exact same interface via a single config flag, with no changes to the routes or data model.

## What you get
- An MLS-style long-form property **description**
- A social **caption** with emoji and hashtags, ready to post
- A short **email blurb** for listing-alert sends
- Deterministic output by default (stable demos) with a documented LLM upgrade path
- A `contentGeneratedAt` timestamp stored on the listing

## Try it live
1. Open **Listings** in the [demo](https://propertyai.kognio.ai) and create a listing (address, beds/baths, price, a feature or two).
2. Leave **auto-generate** on — copy is produced on save.
3. Edit the facts and hit **Regenerate** to see the description, social caption, and email blurb refresh together.

## Under the hood
- **Endpoints:** `POST /api/listings` (auto-generates when `generate: true`), `POST /api/listings/{id}/generate` to (re)generate on demand.
- **Data sources:** the listing's own structured facts (type, specs, features, price, year built).
- **Notable tech:** provider-seam architecture (`LISTING_CONTENT_PROVIDER`) — a deterministic templating provider ships by default and an LLM-backed provider drops in behind the same `generate()` interface. Generated copy is persisted on the listing with a generation timestamp.
