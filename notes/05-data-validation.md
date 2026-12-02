# 05 — Data Validation & Drop-downs

## Concept Summary

Data validation controls what can be typed into a cell. It prevents bad data at entry instead of cleaning it later. The most-used type is a **List** (drop-down); others restrict entries to whole numbers, decimals, dates, or text of a set length. Settings live in **Data → Data Validation**, with optional input messages and error alerts.

## Validation Types

| Type | Use |
| --- | --- |
| List | Drop-down of allowed values, e.g. regions |
| Whole number | e.g. Units between 1 and 1000 |
| Decimal | e.g. price ≥ 0 |
| Date | e.g. order date in 2025 |
| Text length | e.g. product code exactly 6 characters |
| Custom (formula) | e.g. `=COUNTIF($A:$A,A2)=1` to block duplicate IDs |

## Worked Examples

**1. Region drop-down.** Select the Region input cells → Data Validation → Allow: **List** → Source:

```text
North,South,East,West
```

**2. Units must be a whole number ≥ 1.** Select the Units cells → Allow: **Whole number**, minimum `1`. Set the Error Alert style to **Stop** so invalid entries are rejected.

**3. Drop-down from a range (better for long lists).** Put the product names in a helper range (e.g. `Lists!$A$2:$A$8`), then set the List source to `=Lists!$A$2:$A$8`. Editing the helper range updates every drop-down.

## Practice Task

In a copy of [`../practice/sales_data.csv`](../practice/sales_data.csv), add validation to the next 10 blank rows: a Region drop-down, Units as a whole number between 1 and 500, and an input message on the Region column explaining what to pick. Test that a bad entry is rejected.
