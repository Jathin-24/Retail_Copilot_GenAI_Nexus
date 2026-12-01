# TRUTH LAYER AND HALLUCINATION PREVENTION

## Goal

The system should be trustworthy even if Gemini is wrong.

## Architecture

```text
User
 ↓
Gemini Intent Parser
 ↓
Validated Intent JSON
 ↓
Deterministic Query Planner
 ↓
Database / Analytics
 ↓
Calculation Result
 ↓
Evidence Builder
 ↓
Validation Gate
 ↓
Gemini Explanation
 ↓
Final Response Validator
 ↓
User
```

## Gemini intent contract

Gemini should return structured JSON such as:

```json
{
  "intent": "PRODUCT_MONTHLY_PERFORMANCE",
  "product_query": "rice",
  "store_query": null,
  "date_range": {
    "type": "calendar_month",
    "value": "2026-08"
  },
  "requested_metrics": [
    "units_sold",
    "revenue",
    "growth_pct"
  ],
  "needs_clarification": false
}
```

The backend MUST validate this JSON with Pydantic.

Unknown intent:
`UNSUPPORTED`

Ambiguous entity:
`AMBIGUOUS`

Missing required period:
ask a clarification if it cannot be safely resolved.

## Do not trust LLM numbers

Gemini may receive:

```json
{
  "verified_facts": [
    {"metric": "units_sold", "value": 428}
  ]
}
```

It may explain `428`.

It must not be allowed to replace 428 with another number.

## Final response validation

Before rendering:
1. extract factual numeric claims from structured response where practical;
2. compare against allowed evidence;
3. reject/repair unsupported numeric claims;
4. if validation cannot guarantee correctness, render the deterministic structured answer instead of generated prose.

## Evidence model

Every fact should have:
- source type: database/calculation/document;
- source reference;
- period;
- filters;
- formula if calculated.

For database facts, expose friendly evidence such as:
"Sales records: 2026-08-01 through 2026-08-31; Store S001; Product P001."

Do not expose internal secrets or raw SQL unnecessarily.

## Assumption rules

An assumption is allowed only when:
- it is a documented interpretation of an ambiguous user phrase;
- it does not create a new factual value;
- it is displayed to the user.

Example:
"Assumption: 'this month' is interpreted as the current calendar month in the store's configured timezone."

Bad:
"Assuming sales will grow 10%."

Never invent numeric assumptions.

## Refusal examples

### Future popularity
"I can't answer that from the available data. The dataset contains historical sales and inventory records, but it does not contain a validated forecasting model or future-demand information."

### Competitor performance
"I don't have competitor data in the loaded dataset."

### Causal claim
Bad:
"Sales fell because customers disliked the product."

Correct:
"Sales fell 31.4% versus the previous period. The available data does not establish why."

## Recommendation safety

Recommendations must be generated from deterministic rules.

Gemini can phrase them, but the structured recommendation is authoritative.

## Priority

Priority must come from a deterministic priority engine.

Suggested factors:
- stock criticality;
- days of supply;
- revenue impact;
- sales velocity;
- lead time;
- configured thresholds.

The exact scoring formula must be documented in code and UI.

## Audit trail

Store each copilot request with:
- timestamp;
- user question;
- parsed intent;
- data coverage;
- calculation IDs;
- response status;
- recommendation IDs;
- model-call status.

Never store API keys.
