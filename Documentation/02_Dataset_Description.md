# Dataset Description

## Source

Public practice dataset sourced from **Kaggle**, simulating Tesla-style global vehicle delivery and production operations. It is used here purely as a realistic-shaped dataset for demonstrating Excel BI skills — figures are illustrative, not official Tesla financial disclosures.

## Structure

| Property | Value |
|---|---|
| File | `tesla_deliveries_dataset_2015_2025.xlsx` (originally CSV) |
| Rows | 2,640 |
| Columns | 13 |
| Grain | One row per Year–Month–Region–Model combination |
| Time span | 2015–2025 (11 years, monthly) |
| Nulls | 0 across all columns |

## Column Reference

| Column | Type | Notes |
|---|---|---|
| `Year` | Integer | 2015–2025 |
| `Month` | Integer | 1–12 |
| `Region` | Text | Asia, Europe, Middle East, North America (4 categories) |
| `Model` | Text | Model S, Model 3, Model X, Model Y, CyberTracker (5 categories) |
| `Estimated Deliveries` | Integer | Vehicles delivered in the period |
| `Production Units` | Integer | Vehicles manufactured in the period |
| `PRODUCT LEFT` | Integer | **Calculated column**: `Production Units − Estimated Deliveries` |
| `Avg_Price_USD` | Decimal | Average selling price, USD |
| `Battery_Capacity_kWh` | Integer | Battery size |
| `Range_km` | Integer | Vehicle range, km |
| `CO2_Saved_tons` | Decimal | Estimated emissions offset |
| `Source Type` | Text | Estimated (Region), Interpolated (Month), Official (Quarter) — 3 categories |
| `Charging Stations` | Integer | Associated charging infrastructure count |

## Data Quality Observations

- **No missing values** in any column — the dataset required no cleaning for nulls, duplicates removal, or type correction before modeling.
- **Near-uniform distribution across categories**: total Estimated Deliveries per Region range from 6.46M to 6.70M (a ~4% spread), and per Model from 5.11M to 5.38M. Correlations between `Avg_Price_USD`/`Range_km` and `Estimated Deliveries` are close to zero (≈ −0.03 and ≈ −0.01 respectively). This is consistent with the dataset being **synthetically generated for practice purposes** rather than reflecting real-world demand drivers — this is stated transparently rather than over-interpreted as a genuine business finding.
- **Mixed reporting reliability**: only ~33% of rows are tagged `Official (Quarter)`; the rest are `Estimated (Region)` or `Interpolated (Month)`. This is treated as a real data-quality dimension worth surfacing to stakeholders (see the "Source Type" panel in the dashboard).

## Why These Observations Matter for the Project

Documenting what the data *doesn't* show is as important as what it does. Rather than fabricating a false demand-driver narrative (e.g., "premium pricing suppresses deliveries"), this project reports the near-uniformity honestly and focuses the analysis on what the data reliably supports: production/delivery balance, inventory trend, and reporting-method transparency.
