# SYNTHETIC DATA GENERATION SPECIFICATION

Generate a realistic but synthetic retail dataset.

## Size target

Recommended:
- 4–6 stores;
- 150–300 products;
- 6–12 months of historical sales;
- enough transaction rows to demonstrate realistic behavior;
- daily inventory snapshots or equivalent movement records.

Do not create millions of rows unnecessarily.

## Store diversity

Include:
- high-volume store;
- medium-volume store;
- low-volume store;
- mall/high-footfall style store;
- neighborhood style store.

Do not use real customer PII.

## Product categories

Example:
- Grocery
- Beverages
- Dairy
- Snacks
- Personal Care
- Household
- Stationery
- Electronics Accessories

## Seeded edge cases

Explicitly seed products for:
1. imminent stockout;
2. zero-stock;
3. dead stock;
4. slow stock;
5. overstock;
6. strong sales growth;
7. sharp sales decline;
8. normal stable product;
9. supplier delay;
10. inventory mismatch;
11. transfer between stores;
12. returns.

Create a `scenario_manifest.json` describing which synthetic records were seeded for each demo scenario.

## Time

Use a fixed historical range ending near the demo date.

Avoid dependence on today's actual date for generated data unless the app explicitly supports a configurable data "as-of" date.

## Prices

Use plausible INR values.

## Sales generation

Use seeded randomness with:
- category/product demand differences;
- store multipliers;
- weekday effects;
- occasional bursts;
- occasional drops.

Do not use randomness in analytical calculations.

## Inventory

Generate inventory from sales/purchases/movements, then deliberately create a small number of mismatches in a separate validation fixture.

## Reproducibility

Generator must use a fixed seed.

Running it twice should produce the same output.

## Synthetic data disclosure

README must state that all data is synthetic.
