# ALERTS, ATTENTION AND RECOMMENDATIONS

## Alert categories

1. CRITICAL_STOCK
2. LOW_STOCK
3. STOCKOUT_RISK
4. DEAD_STOCK
5. SLOW_MOVING_STOCK
6. OVERSTOCK
7. SALES_SPIKE
8. SALES_DROP
9. INVENTORY_MISMATCH
10. SUPPLIER_DELAY
11. DATA_QUALITY

## Alert object

```json
{
  "alert_id": "A001",
  "severity": "HIGH",
  "type": "STOCKOUT_RISK",
  "store_id": "S001",
  "product_id": "P001",
  "title": "Rice stock may need replenishment",
  "evidence": [],
  "rule": {},
  "recommendation": {}
}
```

## Recommendation object

```json
{
  "recommendation_id": "R001",
  "action": "REORDER",
  "priority": "HIGH",
  "target": {
    "store_id": "S001",
    "product_id": "P001"
  },
  "reason": "...",
  "evidence": [],
  "assumptions": [],
  "calculation": {},
  "policy_evidence": []
}
```

## Recommendation examples

### Low stock
Evidence:
- current stock;
- reorder level;
- velocity;
- lead time;
- inbound purchase.

Action:
reorder if conditions are met.

### Dead stock
Evidence:
- current stock;
- zero sales for configured window.

Actions:
review promotion, pricing, placement or transfer.

Important:
These are operational suggestions, not claims that one action will definitely increase sales.

### Sales spike
Evidence:
- current units;
- baseline units;
- percentage change.

Actions:
check stock coverage, replenishment and transaction anomalies.

### Sales drop
Evidence:
- current units;
- baseline;
- percentage change.

Actions:
review stock availability, pricing/discounts and recent operational changes.

Do not assert causality without evidence.

### Supplier delay
Evidence:
- expected date;
- current date;
- received date/status;
- affected stock coverage.

Action:
follow supplier escalation/replenishment procedure if supported by policy.

## Priority framework

Use configurable deterministic scoring.

Example:

```text
critical stock condition       +50
coverage <= 1 day              +40
coverage <= lead time          +25
high revenue impact            +20
sales spike/drop               +10
supplier delay                 +15
inventory mismatch             +20
```

Then map:
- 80+ CRITICAL
- 55–79 HIGH
- 30–54 MEDIUM
- 10–29 LOW
- below 10 INFO

These values are initial defaults only. Keep them configurable and explain them in methodology.

## Alert deduplication

Do not create a new alert every page refresh.

Use stable alert keys such as:
`type + store_id + product_id + date`

## Explainability UI

Every alert should have:
- "What happened?"
- "Numbers"
- "Rule"
- "Why it matters"
- "Recommended action"
- "Assumptions"
- "Data limitations"

## Human-in-the-loop

Recommendations are suggestions.

The manager remains responsible for:
- approving orders;
- pricing changes;
- transfers;
- promotions;
- supplier actions.

The system must never pretend that a recommendation was executed.
