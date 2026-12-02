# 04 — Conditional Formatting

## Concept Summary

Conditional formatting changes a cell's appearance automatically when its value meets a rule — it turns a wall of numbers into a visual scan. Main types: **highlight rules** (greater than, between, equal to, text contains), **data bars**, **color scales**, and **icon sets**. Rules are managed in **Home → Conditional Formatting → Manage Rules**, and a rule can use a formula for full control.

Examples use [`../practice/sales_data.csv`](../practice/sales_data.csv) (Units in `F2:F31`, UnitPrice in `G2:G31`).

## Key Rules

| Goal | Path |
| --- | --- |
| Highlight values above a number | Conditional Formatting → Highlight Cells Rules → Greater Than |
| Heat-map a range | Conditional Formatting → Color Scales |
| In-cell bars | Conditional Formatting → Data Bars |
| Top/bottom 10 | Conditional Formatting → Top/Bottom Rules |
| Custom logic | Conditional Formatting → New Rule → "Use a formula…" |

## Worked Examples

**1. Highlight bulk orders.** Select `F2:F31` → Highlight Cells Rules → Greater Than → `10` → Light Red Fill.

**2. Color scale on prices.** Select `G2:G31` → Color Scales → Green–Yellow–Red (cheapest = green, most expensive = red — or reverse it, depending on the story).

**3. Formula rule: highlight the whole row for Audio products.** Select `A2:H31` → New Rule → formula:

```excel
=$E2="Audio"
```

Note the `$` locks the column but not the row, so the rule evaluates per row.

## Practice Task

Add a Revenue column, apply a 3-color scale to it, then add a formula rule that bolds/highlights every row where revenue is above the average revenue (hint: compare against `AVERAGE` of the revenue range inside the formula).
