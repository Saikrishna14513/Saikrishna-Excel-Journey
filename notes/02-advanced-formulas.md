# 02 — Advanced Formulas (Lookups & Logic)

## Concept Summary

Lookup functions pull a matching value from another table — the Excel equivalent of a SQL JOIN. `VLOOKUP` is the classic; `INDEX` + `MATCH` is the more flexible pair (it can look left and doesn't break when columns move). `IF` adds conditional logic, and `SUMIF` / `COUNTIF` aggregate with a condition.

Examples use [`../practice/sales_data.csv`](../practice/sales_data.csv) (data rows 2–31; Units in `F`, UnitPrice in `G`, Region in `C`, Product in `D`).

## Key Functions

| Function | Syntax | What it does |
| --- | --- | --- |
| VLOOKUP | `=VLOOKUP(lookup, table, col, FALSE)` | Vertical lookup, exact match with `FALSE` |
| INDEX | `=INDEX(range, row_num)` | Value at a position in a range |
| MATCH | `=MATCH(value, range, 0)` | Position of a value in a range |
| IF | `=IF(test, value_if_true, value_if_false)` | Conditional result |
| SUMIF | `=SUMIF(range, criteria, sum_range)` | Sum where a condition holds |
| COUNTIF | `=COUNTIF(range, criteria)` | Count where a condition holds |
| XLOOKUP | `=XLOOKUP(lookup, lookup_range, return_range)` | Modern lookup (Excel 365) |

## Worked Examples

**1. Look up the price of the product in a given order** (order ID in `K2`):

```excel
=VLOOKUP(K2, A2:G31, 7, FALSE)
```

**2. Same lookup with INDEX-MATCH** (find the region for an order ID):

```excel
=INDEX(C2:C31, MATCH(K2, A2:A31, 0))
```

**3. Flag big orders with IF** (in a new column, row 2):

```excel
=IF(F2>=10, "Bulk order", "Standard")
```

**4. Total units sold in the North region only:**

```excel
=SUMIF(C2:C31, "North", F2:F31)
```

## Practice Task

(a) Use `COUNTIF` to count orders per region. (b) Use `VLOOKUP` to return the SalesRep for order 1015. (c) Add an `IF` column that labels an order "High value" when Units × UnitPrice is over 500.
