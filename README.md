# ⚡ Tesla Global Deliveries & Production Analytics Dashboard

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![PivotTables](https://img.shields.io/badge/Feature-PivotTables%20%26%20PivotCharts-2E7D32?style=flat-square)
![DataModel](https://img.shields.io/badge/Engine-Excel%20Data%20Model-0078D4?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

> A single-page executive dashboard built entirely in Microsoft Excel, analyzing 11 years (2015–2025) of simulated Tesla delivery, production, and charging-infrastructure data across 4 global regions and 5 vehicle models.

---

## 📑 Table of Contents
- [Executive Summary](#-executive-summary)
- [Business Background](#-business-background)
- [Business Problem](#-business-problem)
- [Objectives](#-objectives)
- [Dataset Overview](#-dataset-overview)
- [Data Preparation & Modeling](#-data-preparation--modeling)
- [Excel Features Used](#-excel-features-used)
- [Dashboard Overview](#-dashboard-overview)
- [KPI Definitions](#-kpi-definitions)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Skills Demonstrated](#-skills-demonstrated)
- [Repository Structure](#-repository-structure)
- [How to Use](#-how-to-use)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📊 Executive Summary

This project transforms a raw, 2,640-row transactional dataset (Year × Month × Region × Model) into a single, decision-ready Excel dashboard. Using native Excel Tables, the Excel **Data Model**, PivotTables/PivotCharts, and interactive Slicers, the workbook lets a manager filter deliveries, production, inventory, and charging-station capacity by **Region** and **Model** in real time — without touching a single formula.

The final deliverable is one dark-themed dashboard page combining six PivotCharts and two synchronized slicers, designed to answer the questions a Sales Operations or Regional Manager would ask in a weekly review.

## 🏢 Business Background

The dataset simulates Tesla's global vehicle delivery and production operations from **2015 to 2025**, covering 5 models (**Model S, Model 3, Model X, Model Y, CyberTracker**) across 4 regions (**North America, Europe, Asia, Middle East**). It was sourced as a public practice dataset from **Kaggle** and used here to demonstrate an end-to-end Excel analytics workflow — from raw data to executive dashboard — in a realistic automotive/EV operations context.

## ❓ Business Problem

Operations and sales leadership need to monitor, in one place:
- Whether **production is keeping pace with deliveries** (or building excess inventory)
- Which **models and regions** are driving delivery volume
- How **charging infrastructure** is scaling relative to the vehicle fleet
- How **reliable** the delivery figures are, given they come from three different reporting methods (estimated, interpolated, official)

Without a consolidated view, these questions require manually cross-referencing a 2,640-row raw export every time — which doesn't scale for a recurring management reporting cycle.

## 🎯 Objectives

1. Consolidate 11 years of raw delivery/production data into a governed, single source of truth (Excel Table → Data Model).
2. Build reusable PivotTables that answer specific business questions without manual re-aggregation.
3. Visualize each PivotTable as a PivotChart suited to its data shape (trend, comparison, or composition).
4. Unify all views into one interactive, filterable dashboard using slicers.
5. Package the workbook as a portfolio-ready artifact demonstrating practical Excel BI skills.

## 🗂 Dataset Overview

| Attribute | Detail |
|---|---|
| **Source** | Kaggle (public practice dataset) |
| **Rows** | 2,640 |
| **Columns** | 13 |
| **Time range** | 2015 – 2025 (monthly granularity) |
| **Regions** | North America, Europe, Asia, Middle East |
| **Models** | Model S, Model 3, Model X, Model Y, CyberTracker |
| **Missing values** | None (0 nulls across all columns) |

**Columns:**

| Column | Type | Description |
|---|---|---|
| `Year`, `Month` | Integer | Reporting period |
| `Region` | Text | One of 4 global regions |
| `Model` | Text | One of 5 vehicle models |
| `Estimated Deliveries` | Integer | Vehicles delivered to customers in the period |
| `Production Units` | Integer | Vehicles manufactured in the period |
| `PRODUCT LEFT` | Integer (calculated) | Units produced but not yet delivered (inventory build) |
| `Avg_Price_USD` | Currency | Average selling price for the model/period |
| `Battery_Capacity_kWh` | Numeric | Battery size |
| `Range_km` | Numeric | Vehicle range |
| `CO2_Saved_tons` | Numeric | Estimated emissions offset |
| `Source Type` | Text | How the delivery figure was reported: *Estimated (Region)*, *Interpolated (Month)*, *Official (Quarter)* |
| `Charging Stations` | Integer | Charging stations associated with the model/region/period |

> 📌 Note: As a public practice dataset, delivery/production/pricing figures are near-uniform across models and regions (this is disclosed transparently in [`Documentation/02_Dataset_Description.md`](Documentation/02_Dataset_Description.md) rather than presented as real Tesla financials).

## 🛠 Data Preparation & Modeling

Unlike a Power Query–driven pipeline, this project uses Excel's native **Table → Data Model → PivotTable** pathway:

1. **Excel Table (`Table1`)**: The raw CSV export was loaded into a structured Excel Table (`A1:M2641`) with auto-filters enabled on every column.
2. **Calculated Column**: `PRODUCT LEFT` is a Table-level formula — `=Table1[[#This Row],[Production Units]]-Table1[[#This Row],[Estimated Deliveries]]` — auto-filling for every row and recalculating instantly as new rows are appended.
3. **Data Model connection**: `Table1` is loaded into the Excel **Data Model** (Power Pivot engine) as `WorksheetConnection_...!Table1`, making it queryable by every PivotTable in the workbook from one shared cache.
4. **Six PivotTables**, each built against the Data Model, isolate one business question at a time (see [KPI Definitions](#-kpi-definitions)).
5. **PivotCharts** are layered on each PivotTable for visualization, then re-hosted together on the final dashboard sheet.
6. **Two Slicers** (`Region`, `Model`) are connected to all relevant PivotTables simultaneously, enabling synchronized cross-filtering across the whole dashboard.

Full technical breakdown: [`Documentation/03_Data_Modeling.md`](Documentation/03_Data_Modeling.md)

## 🧰 Excel Features Used

- Excel Tables (structured references)
- Table-level calculated columns
- Excel Data Model (Power Pivot connection)
- PivotTables (6)
- PivotCharts (bar, line, pie, column)
- Slicers (Region, Model) with cross-pivot connections
- Dashboard sheet composition (dark theme, multi-chart layout)

## 📈 Dashboard Overview

![Dashboard Overview](Dashboard/dashboard_overview.png)

The final dashboard sheet (`العرض النهائي` — "Final Display") brings together:

| Panel | Chart Type | Source PivotTable |
|---|---|---|
| Inventory Trend Over Years | Line | `تريند المخزون علي مدار السنة` |
| Sales Growth (Deliveries vs. Production) | Line | `الوحدات المباعة في ال10 سنين` |
| Models Sales | 3D Column | `عدد الموديلات المباعة` |
| Production Unit | Pie | `انتاج كل موديل` |
| Charging Stations | Bar | `عدد محطات شحن كل موديل` |
| Source Type (delivery reporting method) | 3D Column | `ED كل مصدر حسب المنطقة` |

Two slicers — **Region** and **Model** — sit on the left of the dashboard and filter all six panels at once.

Full walkthrough: [`Documentation/05_Dashboard_Explanation.md`](Documentation/05_Dashboard_Explanation.md)

## 📐 KPI Definitions

| KPI | Formula / Pivot Logic | Business Value |
|---|---|---|
| **Total Estimated Deliveries** | `SUM(Estimated Deliveries)` by Model/Year | Tracks core sales volume |
| **Total Production Units** | `SUM(Production Units)` by Model/Year | Tracks manufacturing output |
| **Inventory Build (PRODUCT LEFT)** | `Production Units − Estimated Deliveries` | Flags unsold/undelivered stock accumulation |
| **Fulfillment Rate** | `Deliveries ÷ Production` | Measures how efficiently output converts to delivered sales |
| **Charging Stations per Model** | `SUM(Charging Stations)` by Model | Proxy for infrastructure investment per model line |
| **Delivery Reporting Mix** | `SUM(Estimated Deliveries)` by Source Type | Reveals what share of "deliveries" are official vs. estimated/interpolated |

Full detail with business rationale for each KPI: [`Documentation/04_KPI_Definitions.md`](Documentation/04_KPI_Definitions.md)

## 💡 Key Insights

- **Fulfillment rate is stable at ~93.1%** across all 11 years — production consistently outpaces deliveries by a small, predictable margin rather than a growing backlog.
- **Inventory build (`PRODUCT LEFT`) stays in a tight band of ~166K–183K units/year**, with no visible upward trend — the supply chain is well-balanced, not accumulating structural excess stock.
- **Regional demand is evenly distributed**: Middle East (6.70M), Asia (6.54M), Europe (6.49M), and North America (6.46M) estimated deliveries are all within ~4% of each other — no single region dominates.
- **Model S and Model 3 lead cumulative deliveries** (5.38M and 5.32M respectively) while CyberTracker trails slightly (5.11M), consistent with it being the newest/lowest-volume line.
- **Only ~33% of delivery records are "Official (Quarter)"** — the remaining two-thirds rely on estimated or interpolated figures, which is worth flagging to stakeholders when citing exact delivery totals.
- **Price, range, and battery capacity show almost no correlation with delivery volume** (correlation ≈ 0 for both price and range vs. deliveries) — in this dataset, demand is not being driven by product specs alone, suggesting other factors (regional supply, marketing, macro conditions) would need to be modeled separately.

Full narrative: [`Documentation/06_Business_Insights.md`](Documentation/06_Business_Insights.md)

## ✅ Business Recommendations

1. **Standardize delivery reporting**: Prioritize increasing the share of "Official (Quarter)" figures, since two-thirds of records currently rely on estimates/interpolation.
2. **Maintain current production-to-delivery ratio**: The ~93% fulfillment rate is healthy; any deviation beyond the historical ±3% band should trigger a supply-chain review.
3. **Monitor CyberTracker ramp-up separately**: As the newest model with the lowest cumulative volume, it merits its own trend view rather than being averaged with mature models.
4. **Cross-check charging station rollout against regional delivery share**: Regions should scale charging infrastructure in line with their ~25% share of global deliveries, not uniformly.

Full detail: [`Documentation/07_Recommendations.md`](Documentation/07_Recommendations.md)

## 🧠 Skills Demonstrated

`Excel Tables` · `Structured References` · `Calculated Columns` · `Excel Data Model` · `PivotTables` · `PivotCharts` · `Slicers & Cross-Filtering` · `Dashboard Design` · `Data Storytelling` · `Business KPI Definition`

## 📁 Repository Structure

```
├── README.md
├── LICENSE
├── .gitignore
│
├── Excel_Project/
│   └── Tesla_Global_Deliveries_Dashboard.xlsx   # Full workbook: raw table, 6 pivots, dashboard
│
├── Dataset/
│   └── tesla_deliveries_dataset_2015_2025.xlsx  # Raw source data (Kaggle)
│
├── Dashboard/
│   └── dashboard_overview.png                    # Final dashboard screenshot
│
└── Documentation/
    ├── 01_Business_Problem.md
    ├── 02_Dataset_Description.md
    ├── 03_Data_Modeling.md
    ├── 04_KPI_Definitions.md
    ├── 05_Dashboard_Explanation.md
    ├── 06_Business_Insights.md
    ├── 07_Recommendations.md
    └── 08_Technical_Notes.md
```

## 🚀 How to Use

1. Download `Excel_Project/Tesla_Global_Deliveries_Dashboard.xlsx`.
2. Open in Microsoft Excel (2016+ recommended for full Data Model / Slicer support).
3. Go to the **العرض النهائي** ("Final Display") sheet — this is the dashboard.
4. Use the **Region** and **Model** slicers on the left to filter all six panels simultaneously.
5. To inspect the underlying logic, open any of the six PivotTable sheets and check the PivotTable Field List.

## 🔮 Future Improvements

- Rebuild the data preparation layer in **Power Query** to support refreshing directly from a live CSV/API source.
- Add **DAX measures** in the Data Model for more advanced KPIs (e.g., rolling 12-month fulfillment rate).
- Translate all sheet/slicer labels to English for a fully bilingual version.
- Recreate the dashboard in **Power BI** as a companion cloud-based version.

## 👤 Author

**Fares Mubarak**
Aspiring Data Analyst | Accounting Graduate (Alexandria University, 2024)
[GitHub](https://github.com/Fares-Mubarak) · [Portfolio](https://fares-mubarak.super.site) · [LinkedIn](https://linkedin.com/in/fares-mubarak)

---
*This project is part of a personal portfolio built to demonstrate practical Excel-based Business Intelligence skills for Data Analyst roles.*
