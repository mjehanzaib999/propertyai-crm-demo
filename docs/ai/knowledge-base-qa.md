# Knowledge Base Q&A

**Project:** PropertyAI CRM · **[Live demo →](https://propertyai.kognio.ai)**

## The use case
A large share of tenant questions are routine — office hours, pet policy, how to submit a maintenance request, where to pay rent. Answering them one-by-one burns staff time, and inconsistent answers create confusion. A per-property knowledge base lets the AI handle these FAQs directly and deflect them from the team's queue.

## How the AI works
Each property has its own set of knowledge-base articles. When a question comes in, a retrieval step selects the most relevant articles (a deterministic keyword/overlap match, so demo results repeat — with a vector-search seam documented for production). The selected articles are injected into the prompt, and Claude (via OpenRouter) is instructed to answer **using only** that knowledge base and to defer to a human when the answer isn't there. The same retrieval + grounding is reused inside AI tenant messaging, so routine questions get deflected across every channel and the surfaced articles' use-counts are tracked.

## What you get
- Grounded answers to routine tenant questions, drawn only from approved articles
- Per-property scoping (property-specific articles plus global ones)
- A clean "a team member will follow up" fallback when the KB doesn't cover it
- Deflection tracking — which articles answered which questions (use-counts)
- The same engine powering FAQ deflection inside tenant messaging

## Try it live
1. Open the **Knowledge Base** screen in the [demo](https://propertyai.kognio.ai) and review the seeded articles.
2. Use the **Ask** tester with a question like *"What are the office hours?"* or *"How do I pay rent?"*
3. Note the grounded answer and which articles it cited.

## Under the hood
- **Endpoint:** `POST /api/knowledge/ask` — returns `{ answer, articlesUsed, deflected }`.
- **Data sources:** `KnowledgeArticle` records (active, property-scoped or global), ranked by keyword overlap with the question.
- **Notable tech:** deterministic keyword retrieval with a documented vector-search upgrade seam; strict grounding prompt (answer only from the KB, else defer); article use-count tracking; retrieval shared with the tenant-messaging path for cross-channel FAQ deflection.
