# RETAIL SALES & INVENTORY COPILOT — MASTER BUILD INSTRUCTIONS

## 0. Mission

Build a production-quality, locally runnable Store Manager Copilot for a small retail operation.

The system must:
- load structured retail data from a fixed Excel template;
- maintain stores, products, sales, inventory, purchases and related records;
- calculate all numerical answers deterministically from the loaded data;
- identify stock-out risk, dead/slow stock, overstock and meaningful sales spikes/drops;
- recommend actions with explicit evidence, formulas, thresholds and assumptions;
- answer manager questions in natural language;
- refuse to guess when the data cannot support an answer;
- use Gemini only for language understanding, grounded explanation and embeddings;
- never use an LLM as the source of truth for numerical calculations;
- run entirely locally except Gemini API calls;
- start the entire application with `python app.py` on port `8000`.

## 1. Non-negotiable constraints

1. Backend MUST be Python.
2. Root files MUST include:
   - `app.py`
   - `requirements.txt`
   - `README.md`
3. `python app.py` must start the complete application at `http://localhost:8000`.
4. A judge must not need a second terminal, frontend build command, keypress, migration command or manual setup.
5. Python target: 3.11.
6. Only external API: Gemini.
7. Gemini API key MUST be read from `GEMINI_API_KEY`.
8. Never commit an API key.
9. Gemini model calls and embeddings MUST use Gemini.
10. Embeddings MUST use `gemini-embedding-001`.
11. No OpenAI, Anthropic, Groq, Cohere, Pinecone, Weaviate, hosted Chroma, hosted FAISS or other network provider.
12. Local SQLite, FAISS/Chroma local mode, NumPy, Pandas/Polars and similar libraries are allowed.
13. All sample data and documents must be generated and committed.
14. No model weights.
15. No virtual environments.
16. The application must handle missing/invalid Gemini credentials gracefully.
17. A model failure must never corrupt or replace deterministic results.
18. Numerical answers must originate from deterministic code and database records.
19. Do not invent missing values.
20. Every recommendation must expose evidence and reasoning.
21. Every answer must distinguish facts, calculations, assumptions, estimates and recommendations.
22. If the data is insufficient, return a clear `INSUFFICIENT_DATA` response instead of guessing.

## 2. Important specification conflict

The problem statement is labeled `TRACK_ID=PS03`, but the submission instructions explicitly say:

> The first line of README must be exactly `TRACK_ID=PS6`

Follow the explicit repository/submission instruction. Therefore the generated README MUST have:

`TRACK_ID=PS6`

as its first and only content on line 1.

Do not add Markdown formatting before it.

There is also a demo-duration inconsistency: one section says 2–3 minutes while the final submission section says 5 minutes. Build a concise demo capable of fitting in 3–5 minutes; target approximately 4 minutes.

## 3. Product principle

The central architectural rule is:

DATA → DETERMINISTIC CALCULATION → VALIDATION → EVIDENCE → GEMINI EXPLANATION

Never:

USER → GEMINI → guessed number

Gemini may:
- classify intent;
- extract entities, dates and filters;
- formulate a structured query plan;
- explain verified results;
- summarize verified evidence;
- retrieve relevant business-policy documents using local RAG.

Gemini must NOT:
- calculate authoritative sales totals;
- fabricate stock;
- infer an unavailable metric;
- invent a recommendation not supported by rules/evidence;
- override validation;
- silently assume missing data.

## 4. Build order

Do not start with the chatbot.

Implement in this order:

1. repository scaffold;
2. data model;
3. Excel template;
4. generated sample dataset;
5. import/validation pipeline;
6. deterministic analytics engine;
7. alert engine;
8. recommendation engine;
9. evidence/trace system;
10. dashboard;
11. simulation engine;
12. local document RAG;
13. Gemini intent parsing;
14. grounded response generation;
15. notifications;
16. tests;
17. packaging and fresh-clone verification.

## 5. Definition of done

The project is not complete until:

- `pip install -r requirements.txt` succeeds on Python 3.11;
- `python app.py` starts without manual interaction;
- port 8000 serves the application;
- sample data loads automatically;
- dashboard works without Gemini;
- deterministic analytics work without Gemini;
- simulation works without Gemini;
- chat works with Gemini;
- chat degrades gracefully without Gemini;
- unsupported questions are refused;
- data-quality errors are visible;
- recommendations expose evidence;
- every displayed numerical value is traceable to data/calculation;
- no external network service other than Gemini is contacted;
- a fresh clone works;
- repository contains meaningful incremental commits.

## 6. Coding style

Prefer:
- typed Python;
- small modules;
- pure calculation functions;
- Pydantic schemas;
- explicit error types;
- parameterized SQL;
- unit tests for formulas;
- deterministic random seeds for generated data;
- clear names;
- no hidden global mutable state;
- no giant `app.py`;
- no business logic embedded in HTML templates;
- no duplicated formulas.

Avoid:
- magic numbers;
- LLM-generated SQL executed without validation;
- arbitrary code execution;
- eval/exec;
- unbounded prompts;
- silent exception swallowing;
- hard-coded demo answers;
- fake "AI" that merely returns predefined strings.

## 7. Architecture

Recommended:

Frontend:
- simple static SPA or pre-built React/TypeScript frontend;
- served directly by FastAPI/Starlette;
- no runtime Node dependency.

Backend:
- FastAPI;
- SQLite;
- Pandas or Polars for ingestion/analysis;
- Pydantic;
- openpyxl for Excel;
- optional local FAISS for document retrieval;
- Gemini SDK/API for LLM + embeddings.

Core layers:

`API → Application Services → Analytics/Rules → Repository → SQLite`

AI layer is separate:

`Gemini Gateway → Intent Parser / Explanation Generator`

RAG layer:

`Documents → Gemini Embeddings → Local Vector Index → Evidence Chunks`

## 8. Truth contract

Every analytical response should internally conform to a structure equivalent to:

```json
{
  "status": "ANSWERABLE",
  "intent": "PRODUCT_MONTHLY_PERFORMANCE",
  "scope": {
    "store_ids": ["S001"],
    "product_ids": ["P001"],
    "start_date": "2026-08-01",
    "end_date": "2026-08-31"
  },
  "facts": [],
  "calculations": [],
  "evidence": [],
  "assumptions": [],
  "recommendations": [],
  "data_quality": [],
  "limitations": []
}
```

Valid statuses:
- `ANSWERABLE`
- `INSUFFICIENT_DATA`
- `AMBIGUOUS`
- `DATA_QUALITY_ERROR`
- `UNSUPPORTED`
- `SYSTEM_ERROR`

## 9. Required UX

Main views:
- Overview / Master Dashboard
- Store Detail
- Products
- Inventory
- Sales
- Alerts & Attention
- Recommendations
- Data Upload
- Data Quality
- Simulation
- Copilot Chat
- Methodology / Explainability

The dashboard must be information-dense but not overwhelming.

Prioritize:
1. What needs attention now?
2. Why?
3. What action is suggested?
4. What numbers support it?
5. Which store/product is affected?

## 10. Required demo scenarios

At minimum demonstrate:
1. normal question: monthly product performance;
2. stock-out risk;
3. slow/dead stock;
4. sales spike/drop;
5. recommendation with evidence;
6. difficult question where data is insufficient;
7. one live simulation;
8. data upload/validation if time permits.

## 11. Security

- never expose GEMINI_API_KEY to frontend;
- never put API keys in Git;
- do not log API keys;
- sanitize uploaded filenames;
- validate file types;
- limit upload size;
- parameterize SQL;
- avoid arbitrary file paths;
- do not execute uploaded files;
- do not let Gemini execute arbitrary SQL/code.

## 12. Performance target

The application must start within the stated judge limits.

Prefer precomputed/generated local indexes when possible.

At startup:
- initialize DB;
- ensure schema;
- load/verify sample data;
- load prebuilt RAG index if available.

Do not perform expensive full embedding jobs on every startup.

## 13. Final repository shape

```text
retail-copilot/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── data/
│   ├── retail_data.xlsx
│   ├── policies/
│   └── simulations/
├── frontend/
│   └── dist/
├── src/
│   ├── api/
│   ├── config/
│   ├── db/
│   ├── ingestion/
│   ├── analytics/
│   ├── alerts/
│   ├── recommendations/
│   ├── copilot/
│   ├── rag/
│   ├── simulation/
│   ├── validation/
│   ├── schemas/
│   └── utils/
├── tests/
├── scripts/
└── docs/
```

## 14. Agent policy

Use "agents" only where they add value.

Preferred architecture is deterministic services with a lightweight AI orchestration layer.

Suggested logical workers:
- Intent Agent
- Sales Analytics Service
- Inventory Analytics Service
- Product Analytics Service
- Store Analytics Service
- Alert Engine
- Recommendation Engine
- Evidence/Validation Service
- RAG Retrieval Service
- Response Agent

Only Intent/Response/RAG should normally require Gemini.

Do not create many autonomous LLM agents for arithmetic.

## 15. Final rule

When in doubt, prefer:
- deterministic computation over generation;
- explicit refusal over guessing;
- visible evidence over vague explanation;
- simple architecture over unnecessary agent complexity;
- local components over network dependencies.
