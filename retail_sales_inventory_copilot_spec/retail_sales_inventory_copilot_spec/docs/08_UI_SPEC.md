# UI / UX SPECIFICATION

## Design goal

A busy store manager should understand the situation in seconds.

Avoid:
- giant tables everywhere;
- excessive cards;
- dense colors;
- decorative AI UI;
- unnecessary animations.

Use progressive disclosure:
summary first, details on demand.

## Navigation

Sidebar:
- Overview
- Stores
- Products
- Sales
- Inventory
- Attention
- Recommendations
- Simulation
- Copilot
- Data
- Methodology

## Overview

Top:
- Today's sales
- Units sold
- Active stores
- Critical attention

Main:
- "Needs attention now"
- sales trend
- inventory risk
- store comparison
- top/slow products

## Attention view

Group by:
- Critical
- High
- Medium
- Low

Each row:
product/store
issue
key metric
why
recommended action

## Product view

Filters:
- store;
- category;
- date;
- status.

Show:
- revenue;
- units;
- sales trend;
- stock;
- coverage;
- sell-through;
- margin proxy.

## Store view

Show:
- KPI strip;
- sales chart;
- inventory chart;
- top products;
- alerts;
- recommendations.

## Chat

Chat should not be a blank generic textbox.

Include suggested questions:
- What needs attention today?
- What is running out?
- Which products are overstocked?
- How did Rice perform this month?
- Which store had the highest sales?
- Show sales drops.
- Why is this item flagged?

Answer layout:
1. direct answer;
2. numbers;
3. evidence;
4. recommendation;
5. assumptions/limitations.

## Explainability

Every AI-derived response must have an expandable:
"How this answer was produced"

Show:
- interpreted question;
- filters;
- calculation;
- data period;
- source;
- assumptions;
- document policy evidence where applicable.

## Empty states

Example:
"No sales data exists for this period. I won't estimate it."

## Error states

Example:
"Gemini is unavailable. Your dashboard and deterministic analytics are still working."

## Responsive behavior

Prioritize desktop/laptop because judge interaction is likely desktop.

Do not require external fonts or remote assets.
