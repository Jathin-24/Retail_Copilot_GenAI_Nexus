# MASTER PROMPT FOR OPENAI CODE

You are the lead engineer responsible for implementing the entire Retail Sales and Inventory Copilot repository.

Read ALL Markdown files in `docs/` before changing code.

Treat them as the project specification.

## Absolute priorities

1. Correctness.
2. Deterministic numerical truth.
3. Graceful refusal.
4. Judge-runnable startup.
5. Clean modular engineering.
6. Grounded Gemini usage.
7. Explainability.
8. Usable dashboard.
9. Tests.
10. Demo readiness.

Do not optimize for "more AI". Optimize for trustworthy decision support.

## Before coding

First:
- inspect the repository;
- inspect all docs;
- create a task checklist;
- identify missing dependencies;
- propose the implementation order internally;
- then implement.

Do not ask for confirmation for routine implementation decisions.

## Implementation constraints

Backend: Python 3.11.

Entry point:
`python app.py`

Port:
`8000`

Only external API:
Gemini.

Environment:
`GEMINI_API_KEY`.

Embeddings:
`gemini-embedding-001`.

No other network provider.

## Architecture rules

Implement clear boundaries:

- ingestion;
- validation;
- database;
- deterministic analytics;
- alerts;
- recommendations;
- evidence;
- Gemini;
- RAG;
- simulation;
- API;
- frontend.

Never place business logic into the Gemini prompt.

Never let Gemini calculate authoritative numbers.

Never let Gemini directly execute arbitrary SQL.

## Data-first development

Create:
- synthetic Excel dataset;
- validation fixture;
- policy documents;
- simulation scenarios.

Make data rich enough to demonstrate every required feature.

Use deterministic seed.

## Analytics

Implement all formulas in `03_DETERMINISTIC_ANALYTICS.md`.

Every metric must return structured metadata.

Never silently convert missing data into zero.

Never calculate percentage growth from a zero base.

Never call an estimate a fact.

## AI behavior

Gemini must output validated structured intent.

Pydantic validation is mandatory.

If intent is ambiguous, clarify.

If data is insufficient, refuse.

If Gemini fails:
- deterministic dashboard continues;
- common chat questions may use a deterministic fallback;
- otherwise return a graceful unavailable message.

## RAG

Use RAG only for policy/document questions.

Use Gemini embeddings `gemini-embedding-001`.

Store vectors locally.

No hosted vector database.

## UI

Build:
- Overview;
- Store detail;
- Product;
- Inventory;
- Attention;
- Recommendations;
- Simulation;
- Copilot;
- Data validation;
- Methodology.

Make it visually polished but operationally simple.

## Simulation

Implement the real analytics engine over a simulation state.

Do not fake UI-only changes.

Provide a 30–60 second live scenario.

## Explainability

For every alert/recommendation:
- evidence;
- formula/rule;
- values;
- assumptions;
- limitation.

## Testing

Write unit tests before declaring analytics complete.

Test:
- normal;
- empty;
- zero denominator;
- invalid;
- ambiguous;
- insufficient data;
- model failure;
- malicious prompt;
- unsupported claim.

## Startup

Do not require:
- migrations;
- npm;
- Vite;
- manual indexing;
- keypress.

If frontend source is used, commit built static files and serve them from Python.

## Final validation

Before finishing:

```bash
pip install -r requirements.txt
python app.py
```

Verify:
- port 8000;
- dashboard;
- chat;
- simulation;
- upload;
- alerts;
- recommendations.

Test with Gemini disabled and enabled.

Search repository for secrets.

Search repository for unauthorized external APIs.

Ensure README first line is exactly:
`TRACK_ID=PS6`

## Git

Make meaningful incremental commits, for example:
1. scaffold;
2. data contract;
3. generated data;
4. ingestion;
5. analytics;
6. alerts;
7. recommendations;
8. UI;
9. simulation;
10. Gemini;
11. RAG;
12. tests;
13. packaging;
14. demo polish.

Do not create one giant final commit.

## Final response after implementation

Report:
- what was implemented;
- files created;
- how to run;
- tests run;
- known limitations;
- whether Gemini was tested;
- whether fresh-clone startup was tested.

Do not claim tests passed unless actually run.
