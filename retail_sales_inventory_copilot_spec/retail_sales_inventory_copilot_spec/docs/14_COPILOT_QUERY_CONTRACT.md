# COPILOT QUERY CONTRACT

## Supported intent taxonomy

### SALES
- DAILY_SALES
- WEEKLY_SALES
- MONTHLY_SALES
- SALES_TREND
- SALES_SPIKE
- SALES_DROP
- STORE_SALES_COMPARISON
- PRODUCT_SALES_COMPARISON

### INVENTORY
- CURRENT_STOCK
- LOW_STOCK
- STOCKOUT_RISK
- OVERSTOCK
- DEAD_STOCK
- SLOW_MOVING_STOCK
- INVENTORY_RECONCILIATION

### PRODUCT
- PRODUCT_MONTHLY_PERFORMANCE
- PRODUCT_PERFORMANCE
- PRODUCT_MARGIN_PROXY
- PRODUCT_SELL_THROUGH

### STORE
- STORE_PERFORMANCE
- STORE_COMPARISON

### ATTENTION
- WHAT_NEEDS_ATTENTION
- TOP_ALERTS
- RECOMMENDATIONS

### DOCUMENT
- POLICY_QUESTION
- SOP_QUESTION

### UNSUPPORTED
Anything outside available data/capabilities.

## Entity resolution

For product names:
1. exact product_id/SKU;
2. exact product name;
3. case-insensitive match;
4. controlled fuzzy match.

If multiple products match:
return candidates and ask clarification.

Never silently choose a product from a weak fuzzy match.

## Date resolution

Supported:
- today;
- yesterday;
- this week;
- this month;
- last month;
- date range;
- named month/year.

"Today" uses configured store timezone.

If data does not cover requested period:
say so.

## Store resolution

Support:
- store name;
- store ID;
- "all stores".

If ambiguous:
clarify.

## Query planning

Intent parser produces:
- intent;
- entities;
- date range;
- metrics;
- grouping;
- filters;
- ambiguity status.

Deterministic planner maps this to known service functions.

No free-form LLM-generated execution.

## Example

User:
"How did rice do last month?"

Possible structured intent:

```json
{
  "intent": "PRODUCT_MONTHLY_PERFORMANCE",
  "product_query": "rice",
  "store_scope": "ALL",
  "period": "PREVIOUS_CALENDAR_MONTH",
  "metrics": [
    "units_sold",
    "revenue",
    "growth_pct"
  ]
}
```

Backend resolves:
- exact product(s);
- actual month dates;
- available data.

Then computes.

## Answer template

```text
Direct answer

Numbers:
- ...

Comparison:
- ...

Why:
- ...

Recommendation:
- ...

Evidence:
- ...

Assumptions:
- ...

Limitations:
- ...
```
