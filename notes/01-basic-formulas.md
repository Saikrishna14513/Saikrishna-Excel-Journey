# 01 — Basic Formulas

## Concept Summary

Formulas are how Excel calculates. Every formula starts with `=`. The most common starter functions aggregate a range of numbers: `SUM`, `AVERAGE`, `COUNT`, `MIN`, and `MAX`. Combined with simple arithmetic (`+ - * /`) and cell references, they cover most everyday reporting maths.

The examples below use the sample dataset in [`../practice/sales_data.csv`](../practice/sales_data.csv) (30 sales orders). Open it in Excel — columns: `A` OrderID, `B` OrderDate, `C` Region, `D` Product, `E` Category, `F` Units, `G` UnitPrice, `H` SalesRep. Data rows are 2–31.

## Key Functions

| Function | Syntax | What it does |
| --- | --- | --- |
| SUM | `=SUM(F2:F31)` | Total of a range |
| AVERAGE | `=AVERAGE(G2:G31)` | Mean of a range |
| COUNT | `=COUNT(F2:F31)` | Counts cells containing numbers |
| COUNTA | `=COUNTA(A2:A31)` | Counts non-empty cells (text too) |
| MIN | `=MIN(G2:G31)` | Smallest value |
| MAX | `=MAX(G2:G31)` | Largest value |

## Worked Examples

**1. Add a Revenue column.** Revenue per order = Units × UnitPrice. In `I2`:

```excel
=F2*G2
```

Fill down to `I31`. Then total revenue:

```excel
=SUM(I2:I31)
```

**2. Average order size (units).**

```excel
=AVERAGE(F2:F31)
```

**3. Cheapest and most expensive product price.**

```excel
=MIN(G2:G31)
=MAX(G2:G31)
```

## Practice Task

Using `sales_data.csv`: add a Revenue column, then calculate (a) total revenue, (b) average units per order, and (c) the highest single-order revenue. Format the money cells as currency.
