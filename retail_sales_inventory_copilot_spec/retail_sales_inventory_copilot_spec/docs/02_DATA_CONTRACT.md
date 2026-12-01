# DATA CONTRACT AND EXCEL TEMPLATE

## Workbook

`data/retail_data.xlsx`

The generated workbook is the canonical sample input.

## Stores

Columns:
- store_id: string, unique
- store_name: string
- city: string
- state: string
- timezone: string
- status: Active/Inactive
- opening_time: HH:MM
- closing_time: HH:MM

## Products

Columns:
- product_id
- sku
- product_name
- category
- subcategory
- brand
- unit
- cost_price
- selling_price
- reorder_level
- minimum_stock
- maximum_stock
- supplier_id
- lead_time_days
- status

## Suppliers

Columns:
- supplier_id
- supplier_name
- contact_name
- lead_time_days
- reliability_score
- status

The reliability score is an operational field, not a prediction.

## Sales

Transaction-level preferred schema:
- transaction_id
- timestamp
- store_id
- product_id
- quantity
- unit_price
- discount
- tax
- total_amount
- payment_method

Formula:
`gross = quantity * unit_price`
`net = gross - discount + tax`

Do not recalculate historical transaction amounts silently. Validate them and report mismatches.

## Inventory

Daily or event-level snapshot:
- inventory_id
- timestamp
- store_id
- product_id
- opening_stock
- received_quantity
- sold_quantity
- adjustment_quantity
- closing_stock

Validation:
`expected_closing = opening + received - sold + adjustment`

If actual closing differs, flag reconciliation issue.

## Purchases

Columns:
- purchase_id
- supplier_id
- store_id
- product_id
- order_date
- expected_date
- received_date
- quantity
- unit_cost
- status

Status:
- Ordered
- Partially Received
- Received
- Cancelled

## Stock_Movements

Columns:
- movement_id
- timestamp
- store_id
- product_id
- movement_type
- quantity
- reference_id
- reason

Allowed movement types:
- SALE
- PURCHASE
- RETURN
- TRANSFER_IN
- TRANSFER_OUT
- DAMAGE
- LOSS
- ADJUSTMENT

## Targets

Columns:
- target_id
- store_id
- product_id (nullable when store-level)
- metric
- period
- target_value

## Thresholds

Columns:
- threshold_id
- scope
- metric
- threshold_value
- operator
- severity
- description

Do not bury thresholds in code. Load them from configuration/data when practical.

## Required sample-data characteristics

Generate enough variety to exercise:
- multiple stores;
- multiple categories;
- high-volume products;
- low-volume products;
- seasonal-ish but historical patterns;
- stock-outs;
- near-stock-outs;
- overstock;
- dead stock;
- slow stock;
- sales spikes;
- sales drops;
- returns;
- transfers;
- supplier delays;
- inventory mismatches;
- duplicate/invalid rows in a separate deliberately-bad workbook for validation testing;
- enough dates for month-over-month comparisons.

Use deterministic random seed.

## Data provenance

README must state:
- data is synthetic;
- generated for the project;
- not real customer information;
- generated specifically to exercise normal and edge cases.
