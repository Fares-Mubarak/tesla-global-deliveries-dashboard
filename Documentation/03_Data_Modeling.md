# Data Modeling & Technical Workflow

This project does not use Power Query for transformation — the raw source was already clean (no nulls, consistent types). Instead, the workflow relies on Excel's native **Table → Data Model → PivotTable** pathway, which is documented step-by-step below for full technical transparency.

## Step 1 — Structured Table

The raw data was loaded into an Excel **Table** (`Table1`, range `A1:M2641`) on the sheet `tesla_deliveries_dataset_2015_2`. Using a Table (rather than a plain range) provides:

- Auto-expanding structured references (`Table1[Estimated Deliveries]`)
- Built-in auto-filter dropdowns on every column
- A stable named source for the Data Model connection

## Step 2 — Calculated Column

One column, `PRODUCT LEFT`, is **derived rather than raw**:

```
=Table1[[#This Row],[Production Units]]-Table1[[#This Row],[Estimated Deliveries]]
```

- **Input**: `Production Units`, `Estimated Deliveries` (same row)
- **Transformation**: subtraction
- **Output**: units produced but not yet delivered in that Year/Month/Region/Model slice
- **Purpose**: gives the "Inventory Trend" PivotTable/PivotChart a ready-made inventory-build metric without needing a separate calculation layer downstream

Because it's a Table-level formula, it auto-fills for every existing and future row — no manual copy-paste required.

## Step 3 — Data Model Connection

`Table1` is registered in the workbook's **Data Model** (Power Pivot engine) via a `WorksheetConnection`:

```
WorksheetConnection_tesla_deliveries_dataset_2015_2025.csv.xlsx!Table1
```

This makes the table queryable by PivotTables through the Data Model rather than a direct range reference — the standard approach when a workbook will host multiple PivotTables/PivotCharts that need to share a single, memory-efficient cache and support slicer cross-filtering.

## Step 4 — Six PivotTables

Each PivotTable isolates one business question, all sourced from the same Data Model connection:

| Sheet (Arabic) | Business Question | Row Field | Value Field |
|---|---|---|---|
| `عدد الموديلات المباعة` | Which models sell the most? | Model | Sum of Estimated Deliveries |
| `انتاج كل موديل` | Which models are produced most? | Model | Sum of Production Units |
| `الوحدات المباعة في ال10 سنين` | How do deliveries vs. production trend by year? | Year | Sum of Estimated Deliveries, Sum of Production Units |
| `عدد محطات شحن كل موديل` | How is charging infrastructure distributed by model? | Model | Sum of Charging Stations |
| `تريند المخزون علي مدار السنة` | Is inventory building up over time? | Year | Sum of PRODUCT LEFT |
| `ED كل مصدر حسب المنطقة` | How reliable is our delivery reporting? | Source Type | Sum of Estimated Deliveries |

## Step 5 — PivotCharts

Each PivotTable has a matching PivotChart, chosen to fit the data shape:

- **Line charts** for the two year-over-year trends (inventory, sales growth) — time series belong on a line.
- **3D column / bar charts** for model-level comparisons (models sales, charging stations) — categorical comparison.
- **Pie chart** for production share by model — part-to-whole composition.
- **3D column chart** for source-type reliability mix — categorical comparison across 3 groups.

## Step 6 — Slicers & Cross-Filtering

Two slicers, `Slicer_Region` and `Slicer_Model`, are connected (via **Slicer → Report Connections**) to all PivotTables built on the shared Data Model cache. This is what allows a single click on "Asia" in the Region slicer to simultaneously re-filter all six panels on the final dashboard sheet — without needing six separate filters.

## Step 7 — Dashboard Assembly

The final sheet, `العرض النهائي` ("Final Display"), re-hosts all six PivotCharts plus both slicers on one dark-themed canvas, arranged so related metrics sit next to each other (e.g., Models Sales next to Production Unit; Inventory Trend next to Sales Growth).

## Why Not Power Query / DAX / VBA?

This workbook intentionally demonstrates a **native Excel Table + Data Model + PivotTable** workflow, since the source data required no multi-step transformation (no unpivoting, merging multiple sources, or type cleanup). This is documented honestly here — rather than listing tools not actually used — so the repository accurately reflects the skills demonstrated. Extending the project with Power Query and DAX measures is listed under [Future Improvements](../README.md#-future-improvements).
