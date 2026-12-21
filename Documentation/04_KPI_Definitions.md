# KPI Definitions

| Measure | Calculation | Interpretation |
|---|---|---|
| Estimated deliveries | `SUM(Estimated Deliveries)` | Simulated deliveries in the filter context |
| Production units | `SUM(Production Units)` | Simulated production in the filter context |
| Production less deliveries | `SUM(Production Units) - SUM(Estimated Deliveries)` | Period flow difference, not inventory |
| Delivery-to-production ratio | `SUM(Estimated Deliveries) / SUM(Production Units)` | Weighted by production; undefined at zero production. Reconciled outside the original dashboard |
| Charging values by model | `SUM(Charging Stations)` by model | Sum of source values, not a verified count of unique sites |
| Delivery reporting mix | `SUM(Estimated Deliveries)` by `Source Type` | Delivery volume by simulated method label, not source verification |

The ratio is 93.12% overall. `Official (Quarter)` accounts for 8,707,564 simulated deliveries, 33.24% of delivery volume, and 884 of 2,640 rows (33.48%). The row share and volume share are different measures.
