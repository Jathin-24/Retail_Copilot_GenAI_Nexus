# DETERMINISTIC ANALYTICS SPECIFICATION

All authoritative numerical results must be produced by deterministic Python/SQL.

## 1. Revenue

For selected transactions:

`revenue = SUM(total_amount)`

## 2. Units sold

`units_sold = SUM(quantity)`

## 3. Transaction count

`transaction_count = COUNT(DISTINCT transaction_id)`

## 4. Average order value

`AOV = revenue / transaction_count`

If transaction count is zero:
return null/NA and explain.

## 5. Average selling price

`ASP = revenue / units_sold`

If units sold is zero:
return null/NA.

## 6. Sales growth

For current and comparison periods:

`growth_pct = ((current - previous) / previous) * 100`

If previous is zero:
do not fabricate a percentage.
Return `UNDEFINED_DUE_TO_ZERO_BASE`.

## 7. Daily sales velocity

For a defined historical window:

`velocity = units_sold / number_of_observed_days`

Be explicit whether the denominator is:
- calendar days;
- store-open days;
- days with available sales records.

Prefer observed calendar/store-open coverage and expose the method.

## 8. Stock coverage

`days_of_supply = current_stock / average_daily_units_sold`

Only calculate if average daily sales > 0.

If velocity is zero:
days_of_supply is `UNDEFINED`, not infinity in user-facing text.

## 9. Stock-out risk

This is an operational estimate, not a guaranteed future event.

A basic deterministic rule:
- calculate current stock;
- calculate historical average daily units sold over configured window;
- calculate days of supply;
- compare to configured lead time and critical thresholds.

Example:
`risk = HIGH` when `days_of_supply <= lead_time_days`
and stock is above zero.

`risk = CRITICAL` when current stock <= critical threshold or coverage <= 1 day.

Exact thresholds must be configurable and visible.

Wording must say:
"At the observed sales rate, current stock covers approximately X days."

Never:
"This will definitely run out in X days."

## 10. Reorder recommendation

Recommend reorder when:
- current stock <= reorder_level;
OR
- days_of_supply <= lead_time_days;
AND
- no sufficient pending purchase exists.

Possible suggested order quantity:
`max_stock - current_stock - pending_inbound`

Clamp at zero.

Label it as a calculated replenishment quantity, not a forecast.

## 11. Overstock

Define using configured maximum_stock:
`overstock_units = max(current_stock - maximum_stock, 0)`

Optional duration condition:
- current stock > maximum_stock;
- and sales velocity is below configured threshold.

Do not call something overstocked without a configured rule.

## 12. Dead stock

Example configurable rule:
- current stock > 0;
- units sold over last N days = 0.

Use "dead stock" only if the configured rule explicitly defines it.

## 13. Slow-moving stock

Example:
- current stock > 0;
- sales velocity below configured threshold;
- period >= configured observation window.

Show the rule.

## 14. Sales spike

Baseline:
`baseline = average daily units over prior N comparable days`

Spike:
`((current - baseline) / baseline) * 100 >= spike_threshold`

If baseline is zero:
do not calculate percentage.

Use robust baseline options only if documented and deterministic.

## 15. Sales drop

Same formula, using negative threshold.

## 16. Sell-through rate

For a defined period:

`sell_through = units_sold / (opening_stock + received_stock)`

If denominator is zero:
undefined.

## 17. Store ranking

Rank by selected metric using deterministic sort.

Tie-breaking must be stable:
1. metric descending;
2. store_id ascending.

## 18. Product contribution

`product_revenue / total_revenue * 100`

Only when total revenue > 0.

## 19. Profit proxy

If cost and selling data are valid:

`gross_margin_value = revenue - (units_sold * cost_price)`

This is a gross-margin proxy and excludes unmodeled costs.

Do not call it net profit.

## 20. Inventory reconciliation

For each applicable record:

`opening + received - sold + adjustment = closing`

Any mismatch beyond configured tolerance becomes a data-quality event.

## 21. Missing data

Every metric function must have explicit handling for:
- no rows;
- missing values;
- zero denominators;
- invalid dates;
- duplicate IDs;
- inconsistent relationships.

Return structured status, not arbitrary zero.

## 22. Evidence

Every calculation object should store:
- metric;
- value;
- formula;
- input records/aggregates;
- period;
- filters;
- configuration/threshold IDs.

This becomes the evidence shown to the user.
