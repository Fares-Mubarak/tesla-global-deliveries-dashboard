# Tesla Global Deliveries & Production Analytics Dashboard

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![PivotTables](https://img.shields.io/badge/Feature-PivotTables%20%26%20PivotCharts-2E7D32?style=flat-square)
![DataModel](https://img.shields.io/badge/Engine-Excel%20Data%20Model-0078D4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

An Excel dashboard built with a structured table, the Excel Data Model, six PivotTables and two slicers. It uses **simulated practice data**, not Tesla disclosures.

[Dashboard workbook](Excel_Project/Tesla_Global_Deliveries_Dashboard.xlsx) · [Raw workbook](Dataset/tesla_deliveries_dataset_2015_2025.xlsx) · [Portfolio case study](https://fares-mubarak-portfolio.pages.dev/case-studies/delivery-dashboard.html)

![Excel dashboard with six charts and Region and Model slicers](Dashboard/dashboard_overview.png)

## Reconciled metrics

The raw workbook contains **2,640 distinct year × month × region × model rows**, 12 source columns and 11 calendar years (2015–2025). The dashboard input has a 13th, calculated column.

| Metric | Calculation | Simulated result |
|---|---|---|
| Production | Sum of production units | 28,131,437 |
| Deliveries | Sum of estimated deliveries | 26,194,607 |
| Production less deliveries | Sum of production minus sum of deliveries | 1,936,830 |
| Delivery-to-production ratio | Sum of deliveries divided by sum of production | 93.12% overall; 92.61%–93.45% by year |

The ratio is a reconciliation from source, not a native dashboard card or an order fulfillment SLA. The legacy `PRODUCT LEFT` and inventory labels refer to a **period flow difference**, not stock on hand. The chart labeled *Sales Growth* plots delivery and production totals, not a growth rate. `Official (Quarter)` is a category in simulated data, not a certification. The raw export uses `Cybertruck`; the embedded workbook uses `CyberTracker` for the same rows. Align these values if combining exports. Charging-station counts should not be interpreted as unique sites without checking their geography and time grain.

## Refresh and verification

1. Open the dashboard workbook in desktop Microsoft Excel with Data Model support. Keep an unchanged copy. The dashboard sheet is labeled `العرض النهائي`.
2. Update the rows in `Table1`, keeping the headers and calculated column. Use **Data → Refresh All** and check for errors.
3. Clear the slicers and reconcile the two totals against `Table1`; then check a known Region × Model combination and confirm all six panels respond as intended. The package contains both slicer definitions and their six connections, but that is not a live Excel refresh test.

## Documentation

- [Business question](Documentation/01_Business_Problem.md)
- [Dataset](Documentation/02_Dataset_Description.md)
- [Data model](Documentation/03_Data_Modeling.md)
- [KPI definitions](Documentation/04_KPI_Definitions.md)
- [Dashboard guide](Documentation/05_Dashboard_Explanation.md)
- [Reconciled observations](Documentation/06_Business_Insights.md)
- [Recommendations](Documentation/07_Recommendations.md)
- [Technical notes](Documentation/08_Technical_Notes.md)
