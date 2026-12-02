# 03 — Pivot Tables & Pivot Charts

## Concept Summary

A PivotTable summarises a large dataset by grouping rows and aggregating values — no formulas needed. You drag fields into four areas: **Rows** (grouping), **Columns** (cross-tab), **Values** (aggregation: sum, count, average), and **Filters** (page-level filter). A PivotChart is a chart linked to a PivotTable that updates as you rearrange it.

Examples use [`../practice/sales_data.csv`](../practice/sales_data.csv).

## How to Build One

1. Click any cell in the data → **Insert → PivotTable** → OK (new worksheet).
2. Drag fields: e.g. `Region` → Rows, `Units` → Values.
3. Change the aggregation via **Value Field Settings** (Sum → Average / Count).
4. Add a Revenue column to the source data first (`=F2*G2`) if you want revenue pivots.
5. **Insert → PivotChart** for a linked chart; use slicers (**Insert → Slicer**) for interactive filtering.

## Worked Examples

**1. Total units by Region** — Rows: `Region`, Values: `Units` (Sum).

| Region | Sum of Units |
| --- | --- |
| East | 49 |
| North | 81 |
| South | 76 |
| West | 74 |

**2. Orders by Product and Region** — Rows: `Product`, Columns: `Region`, Values: `OrderID` (Count).

**3. Average unit price by Category** — Rows: `Category`, Values: `UnitPrice` (Average).

## Practice Task

Build a PivotTable of total revenue by `SalesRep`, sort it descending, then add a bar PivotChart and a `Region` slicer. Which rep leads overall, and does the leader change when you filter to one region?
