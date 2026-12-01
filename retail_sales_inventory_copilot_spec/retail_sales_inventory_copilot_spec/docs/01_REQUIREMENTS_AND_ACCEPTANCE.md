# REQUIREMENTS & ACCEPTANCE TESTS

## Functional requirements

### FR-01 Data ingestion
The application accepts a predefined Excel workbook format.

Required sheets:
- Stores
- Products
- Sales
- Inventory
- Purchases
- Stock_Movements
- Suppliers
- Targets
- Thresholds

Optional:
- Documents_Metadata

### FR-02 Data validation
Validate:
- required sheets;
- required columns;
- data types;
- dates;
- IDs;
- foreign keys;
- duplicate transaction IDs;
- negative quantities where invalid;
- impossible prices;
- invalid store/product relationships;
- inventory reconciliation;
- missing critical fields.

Errors must be categorized:
- ERROR: blocks import;
- WARNING: import may proceed;
- INFO.

### FR-03 Master dashboard
Show:
- total stores;
- active stores;
- product count;
- today's revenue;
- today's units sold;
- transaction count;
- critical/high/medium alerts;
- top products;
- sales trend;
- inventory attention;
- store comparison.

### FR-04 Store dashboard
For each store:
- revenue;
- units;
- transactions;
- AOV;
- product performance;
- inventory;
- stock risk;
- slow stock;
- sales trend;
- alerts;
- recommendations.

### FR-05 Product analytics
Support:
- daily sales;
- weekly sales;
- monthly sales;
- revenue;
- units;
- average selling price;
- growth/change;
- stock;
- stock coverage;
- sell-through;
- slow-moving status.

### FR-06 Inventory analytics
Support:
- current stock;
- reorder threshold;
- minimum stock;
- days of supply;
- stock velocity;
- stock-out risk;
- overstock;
- dead/slow stock;
- stock movement;
- reconciliation.

### FR-07 Sales anomaly detection
Detect spikes/drops using documented deterministic rules.

Never call something anomalous merely because Gemini says so.

### FR-08 Recommendations
Each recommendation must include:
- action;
- priority;
- affected entity;
- evidence;
- calculation;
- threshold/rule;
- assumptions;
- limitation.

### FR-09 Natural language copilot
Questions such as:
- "What is running out?"
- "Which products are overstocked?"
- "How did rice perform this month?"
- "Which store sold the most?"
- "Why is Product X flagged?"
- "Show sales drops today."
- "What needs attention right now?"

### FR-10 Refusal behavior
Examples:
- future popularity without forecasting data/model;
- competitor sales;
- customer demographics not present;
- supplier quality not present;
- exact cause of a sales change when causal evidence is absent.

Response should explain why the question cannot be answered.

### FR-11 RAG
Use RAG only for unstructured documents such as:
- inventory policy;
- reorder SOP;
- return policy;
- supplier policy;
- store operating rules.

Numerical retail facts must come from SQL/analytics.

### FR-12 Simulation
Provide:
- normal day;
- spike;
- drop;
- stock-out;
- dead stock;
- supplier delay;
- inventory mismatch.

Live simulation must run for roughly 30–60 seconds and visibly update the application.

## Acceptance tests

### AT-01 Startup
Command:
`python app.py`

Expected:
- no prompt;
- server on port 8000;
- UI available.

### AT-02 Missing Gemini key
Expected:
- app still starts;
- dashboard and deterministic analytics work;
- chat displays a useful degraded-mode message.

### AT-03 Numerical truth
Question:
"How many units of P001 sold in August?"

Expected:
answer equals database aggregation exactly.

### AT-04 Unknown product
Question:
"How did UltraPhone 9000 perform?"

Expected:
`INSUFFICIENT_DATA` or `AMBIGUOUS`, never invented metrics.

### AT-05 Ambiguous product
If multiple product names match:
ask for clarification or show exact candidates.

### AT-06 Missing date data
Question requires a period outside loaded data.

Expected:
explicit data-coverage limitation.

### AT-07 Stock risk
A configured low-stock product must trigger alert according to the documented formula.

### AT-08 Dead stock
A product with zero sales over the configured window and positive stock must trigger the configured slow/dead stock rule.

### AT-09 Sales spike
A seeded simulation spike must trigger the deterministic anomaly detector.

### AT-10 Inventory mismatch
A deliberately inconsistent record must produce a data-quality warning/error.

### AT-11 Recommendation evidence
Every recommendation shown in UI has a "Why?" or equivalent detail.

### AT-12 Gemini hallucination resistance
Mock Gemini output containing a wrong number. Validation must prevent that number from replacing deterministic facts.

### AT-13 SQL safety
Natural language must never be directly concatenated into SQL.

### AT-14 Network restriction
Only Gemini network traffic is permitted.

### AT-15 Fresh clone
On a clean Python 3.11 environment:
`pip install -r requirements.txt`
then
`python app.py`
must work.

## Non-functional acceptance

- modular;
- readable;
- typed where practical;
- tested;
- graceful errors;
- responsive UI;
- no secrets;
- deterministic analytics;
- reproducible sample data.
