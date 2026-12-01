# PROJECT STRUCTURE AND MODULE RESPONSIBILITIES

Recommended:

```text
app.py
requirements.txt
README.md
src/
  api/
    routes_dashboard.py
    routes_chat.py
    routes_data.py
    routes_simulation.py
  config/
    settings.py
  db/
    database.py
    models.py
    repositories.py
  schemas/
    analytics.py
    chat.py
    data.py
  ingestion/
    excel_reader.py
    normalizer.py
    validator.py
    importer.py
  analytics/
    sales.py
    inventory.py
    products.py
    stores.py
    trends.py
    anomalies.py
  alerts/
    engine.py
    dedup.py
  recommendations/
    rules.py
    priority.py
    engine.py
  copilot/
    intent.py
    planner.py
    answer.py
    validators.py
  gemini/
    client.py
    prompts.py
  rag/
    ingest.py
    retriever.py
    index.py
  simulation/
    engine.py
    scenarios.py
    state.py
    stream.py
  evidence/
    builder.py
    trace.py
  utils/
    dates.py
    logging.py

tests/
  test_sales.py
  test_inventory.py
  test_anomalies.py
  test_recommendations.py
  test_validation.py
  test_chat_guard.py

data/
  retail_data.xlsx
  bad_retail_data.xlsx
  policies/
    inventory_policy.md
    reorder_policy.md
    returns_policy.md
    transfer_policy.md
    supplier_policy.md
```

## app.py

Responsibilities:
- create FastAPI application;
- register routes;
- mount static frontend;
- initialize DB;
- load sample data;
- load RAG index;
- start server on port 8000.

Keep it small.

Use:
`uvicorn.run(app, host="0.0.0.0", port=8000)`

## Database

SQLite tables should reflect the data contract.

Use foreign keys where appropriate.

## Repository layer

No route should contain raw SQL business logic.

## Analytics

Prefer pure functions:

```python
def calculate_days_of_supply(
    current_stock: float,
    average_daily_units: float,
) -> MetricResult:
    ...
```

## Evidence

Calculation result should retain enough metadata to explain itself.

## Copilot planner

Convert validated intent into a deterministic service call.

Example:

```text
PRODUCT_MONTHLY_PERFORMANCE
→ product analytics service
→ SQL aggregation
→ calculations
→ evidence
```

Never let Gemini directly execute arbitrary SQL.

## Testing

Test formulas independently.

Test end-to-end:
question → intent → analytics → evidence → response.
