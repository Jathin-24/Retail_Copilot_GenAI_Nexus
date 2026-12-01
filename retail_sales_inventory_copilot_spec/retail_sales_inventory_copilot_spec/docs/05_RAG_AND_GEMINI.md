# GEMINI + LOCAL RAG SPECIFICATION

## Gemini is the only external API

Use:
- Gemini LLM for natural-language intent and grounded response generation;
- `gemini-embedding-001` for embeddings.

Do not use any other external service.

## RAG scope

RAG is for documents, not numerical transaction analytics.

Good RAG sources:
- inventory SOP;
- reorder policy;
- returns policy;
- transfer policy;
- supplier policy;
- store operating policy.

Bad RAG source:
- current sales totals;
- current stock;
- daily revenue.

Those must come from SQLite/analytics.

## Local RAG pipeline

```text
Markdown/PDF/TXT documents
 ↓
chunk
 ↓
Gemini embedding
 ↓
local vector index
 ↓
query embedding
 ↓
local similarity search
 ↓
top-k evidence chunks
 ↓
Gemini explanation
```

Do not call a hosted vector database.

If using FAISS:
- persist the index locally;
- persist metadata mapping vector IDs to document chunks;
- keep startup fast.

If embedding generation would make startup too slow, precompute the index and commit it.

## Grounded response prompt

Gemini should receive:
1. user question;
2. structured intent;
3. verified numerical facts;
4. calculations;
5. recommendations;
6. retrieved policy evidence;
7. explicit instruction not to introduce unsupported facts.

It should return structured output.

## Required response sections

Where relevant:
- Answer
- Numbers
- Why
- Evidence
- Assumptions
- Recommendation
- Limitations

## Model failure

If Gemini is unavailable:
- dashboard remains functional;
- deterministic insights remain functional;
- chat may fall back to a small rule-based intent parser for common intents;
- otherwise state that conversational interpretation is unavailable.

Do not fabricate.

## API key handling

Read only from:
`os.environ.get("GEMINI_API_KEY")`

Never:
- hard-code;
- commit;
- send to frontend;
- display in logs.

## Network discipline

The application must not contact:
- analytics APIs;
- hosted databases;
- hosted vector stores;
- telemetry providers;
- remote fonts required for UI;
- unrelated CDNs.

Prefer bundled/static frontend assets.
