# Tesla-Style Deliveries | Reconciling production and deliveries in Excel

**Business question:** How closely do deliveries track production, and how can a planning team compare that gap across periods, regions and models?

This project uses **simulated practice data**, not Tesla disclosures.

[Dashboard workbook](Excel_Project/Tesla_Global_Deliveries_Dashboard.xlsx) · [Raw workbook](Dataset/tesla_deliveries_dataset_2015_2025.xlsx) · [Portfolio case study](https://fares-mubarak-portfolio.netlify.app/case-studies/delivery-dashboard.html)

## What the reconciliation found

| Simulated metric | Calculation | Result |
| --- | --- | --- |
| Production | Sum of production units | **28,131,437** |
| Deliveries | Sum of estimated deliveries | **26,194,607** |
| Production less deliveries | Production minus deliveries | **1,936,830** |
| Delivery-to-production ratio | Total deliveries divided by total production | **93.12%** overall; **92.61%–93.45%** by year |

**How to use it:** Filter by Region and Model to compare the period gap. Treat the gap as a signal to investigate, not stock on hand. Measuring inventory would require beginning and ending inventory and the relevant movements. The ratio was reconciled from the source; it is not a native dashboard card or an order fulfillment SLA.

## How the dashboard was built

**Tools:** Microsoft Excel, structured tables, the Excel Data Model, PivotTables, PivotCharts and slicers. The source has **2,640 distinct year × month × region × model rows**, **12 source columns**, and **11 calendar years (2015–2025)**. The reporting table adds a **13th** calculated column. Two slicers are connected to six PivotTables, so analysts can review the same Region and Model selection across the report.

![Excel dashboard with six charts and Region and Model slicers](Dashboard/dashboard_overview.png)

### Legacy labels in the workbook

- `PRODUCT LEFT` and inventory labels refer to a period flow difference, not stock on hand. *Sales Growth* plots production and delivery totals, not a growth rate.
- `Official (Quarter)` is a simulated category, not a certification. The source uses `Cybertruck`; the dashboard workbook uses `CyberTracker` for the same rows. Align the names before combining exports.
- Do not treat charging-station counts as unique sites without checking the geographic and time grain.

## Refresh and verify

1. Open the dashboard in desktop Microsoft Excel with Data Model support and keep an unchanged copy. The dashboard sheet is `العرض النهائي`.
2. Update `Table1`, retaining its headers and calculated column, then use **Data → Refresh All**.
3. Clear both slicers and reconcile the totals against `Table1`. Apply a known Region × Model combination and verify that all six panels respond. The workbook's slicer definitions and connections were checked; a live desktop Excel refresh has not been verified.

## Project documentation

[Business question](Documentation/01_Business_Problem.md) · [Dataset](Documentation/02_Dataset_Description.md) · [Data model](Documentation/03_Data_Modeling.md) · [KPI definitions](Documentation/04_KPI_Definitions.md)

[Dashboard guide](Documentation/05_Dashboard_Explanation.md) · [Reconciled observations](Documentation/06_Business_Insights.md) · [Recommendations](Documentation/07_Recommendations.md) · [Technical notes](Documentation/08_Technical_Notes.md) · [MIT license](LICENSE)
