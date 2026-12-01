# LIVE SIMULATION SPECIFICATION

## Purpose

Demonstrate that the system reacts to changing retail conditions in real time.

## Duration

Default:
60 seconds.

Optional:
30 seconds.

Map simulated business time:
12 store-hours → 60 real seconds.

Therefore:
1 real second ≈ 12 simulated minutes.

## Architecture

Do not mutate the source Excel file during simulation.

Instead:
- load baseline state;
- create a simulation session;
- maintain an in-memory event stream;
- update a simulation state;
- calculate analytics against simulation state;
- stream updates to UI.

Use WebSocket or Server-Sent Events if convenient.

## Simulation controls

- scenario;
- store;
- duration;
- speed;
- start;
- pause;
- reset.

## Required scenarios

### Scenario 1 — Normal Day
Normal transaction flow.

### Scenario 2 — Sales Spike
Inject a burst in sales for a selected product.

Expected:
- sales spike alert;
- increased velocity;
- stock coverage decreases;
- possible replenishment recommendation.

### Scenario 3 — Sales Drop
Reduce sales rate.

Expected:
- sales drop alert;
- no false stockout alert merely due to sales falling.

### Scenario 4 — Imminent Stockout
Start with low stock and normal/high velocity.

Expected:
- stockout risk;
- critical alert;
- reorder recommendation.

### Scenario 5 — Dead Stock
Keep inventory high while sales remain zero.

Expected:
- dead/slow stock alert.

### Scenario 6 — Supplier Delay
Pending purchase expected before stock runs out, then mark it delayed.

Expected:
- supplier delay alert;
- stock risk escalates if supported by calculations.

### Scenario 7 — Inventory Mismatch
Introduce a reconciliation discrepancy.

Expected:
- data-quality/inventory mismatch alert;
- recommendation should focus on reconciliation, not automatic reorder.

## Simulation UI

Show:
- simulated clock;
- current revenue;
- units sold;
- inventory;
- event stream;
- alerts appearing live;
- recommendations appearing live;
- play/pause/reset.

## Important

Simulation must use the same production analytics functions as normal data.

Do not create separate fake formulas for simulation.

The point is to prove that the real engine reacts correctly.
