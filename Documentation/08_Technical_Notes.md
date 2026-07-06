# Technical Notes

## File Details

| File | Format | Notes |
|---|---|---|
| `Excel_Project/Tesla_Global_Deliveries_Dashboard.xlsx` | Excel Workbook (.xlsx) | Contains raw data table, 6 PivotTable/PivotChart sheets, and final dashboard sheet |
| `Dataset/tesla_deliveries_dataset_2015_2025.xlsx` | Excel Workbook (.xlsx) | Original raw export as sourced from Kaggle, before any Table/Data Model work |

## Workbook Internals (verified at file level)

- **Underlying format**: Office Open XML (`.xlsx`), created and last saved in Excel (build 16.x / 2306+ compatible).
- **Pivot caches**: 7 `pivotCacheDefinition` parts backing 6 `pivotTable` parts — each PivotTable retains its own cache rather than a single shared OLAP cube, while still connecting through the workbook's Data Model (`xl/model/item.data` is present, confirming Power Pivot/Data Model usage).
- **Slicers**: 2 slicer caches (`Region`, `Model`) plus their slicer definitions, connected across multiple PivotTables for synchronized cross-filtering.
- **Charts**: 12 chart parts (with matching style/color parts), rendering as 6 distinct PivotCharts on the final dashboard (some charts use paired series, e.g., the dual-line Sales Growth panel).
- **No VBA/macros**: Confirmed no `vbaProject.bin` part in the archive — this is a formula/PivotTable-only workbook, not a macro-enabled one (`.xlsx`, not `.xlsm`).
- **Calculated column formula** (Table-level, auto-filling):
  ```
  =Table1[[#This Row],[Production Units]]-Table1[[#This Row],[Estimated Deliveries]]
  ```

## Sheet Map

| Sheet Name (as stored) | Purpose |
|---|---|
| `tesla_deliveries_dataset_2015_2` | Raw data table (`Table1`, `A1:M2641`) |
| `عدد الموديلات المباعة` | PivotTable — Estimated Deliveries by Model |
| `انتاج كل موديل` | PivotTable — Production Units by Model |
| `الوحدات المباعة في ال10 سنين` | PivotTable — Deliveries vs. Production by Year |
| `عدد محطات شحن كل موديل` | PivotTable — Charging Stations by Model |
| `تريند المخزون علي مدار السنة` | PivotTable — PRODUCT LEFT (inventory) by Year |
| `ED كل مصدر حسب المنطقة` | PivotTable — Estimated Deliveries by Source Type |
| `العرض النهائي` | Final dashboard (all 6 PivotCharts + 2 slicers) |

> Sheet names and labels remain in Arabic in the original workbook, reflecting the author's working language. All documentation in this repository is provided in English for portfolio/recruiter accessibility, with the original sheet names cross-referenced above.

## Reproducibility

Since `saveData="0"` is set on the pivot caches, the workbook does **not** embed a duplicate copy of the source data inside each cache — pivots refresh from `Table1` directly. This means opening the file and pressing **Data → Refresh All** will safely rebuild every PivotTable/PivotChart from the current state of the raw table without bloating file size.

## Known Limitations

- Dataset is a synthetic Kaggle practice dataset — absolute figures (deliveries, pricing, CO₂) should not be read as real Tesla financial or operational data.
- No Power Query or DAX layer — all transformation is a single Table-level calculated column, which is appropriate given the source required no multi-step cleaning (see [`03_Data_Modeling.md`](03_Data_Modeling.md) for the rationale).
- Dashboard sheet labels are in Arabic; an English-labeled version is listed under [Future Improvements](../README.md#-future-improvements).
