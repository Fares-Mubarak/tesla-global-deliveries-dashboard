# KPI Definitions

## 1. Total Estimated Deliveries
- **Calculation**: `SUM(Estimated Deliveries)`, sliced by Model / Year / Region
- **Why it matters**: The primary top-line sales metric — the number stakeholders track first in any review.
- **Business value**: Establishes overall commercial performance and growth trend.
- **Decision supported**: Sales target-setting, regional resource allocation.

## 2. Total Production Units
- **Calculation**: `SUM(Production Units)`, sliced by Model / Year
- **Why it matters**: Manufacturing output must be compared against deliveries to detect over- or under-production.
- **Business value**: Confirms whether factory capacity is aligned with demand.
- **Decision supported**: Production planning, capacity investment.

## 3. Inventory Build (PRODUCT LEFT)
- **Calculation**: `Production Units − Estimated Deliveries` (row-level calculated column, then summed by Year)
- **Why it matters**: A rising trend would signal unsold stock accumulating; a falling trend could signal under-supply risk.
- **Business value**: Early warning indicator for supply-chain imbalance.
- **Decision supported**: Adjusting production schedules, logistics prioritization.
- **Observed value**: Stable at ~166K–183K units/year across the full 2015–2025 period — no structural drift in either direction.

## 4. Fulfillment Rate
- **Calculation**: `SUM(Estimated Deliveries) ÷ SUM(Production Units)`
- **Why it matters**: Normalizes deliveries against production to give a single efficiency percentage, comparable across years even as absolute volumes change.
- **Business value**: A single number leadership can track quarter over quarter.
- **Decision supported**: Whether current production/delivery balance needs intervention.
- **Observed value**: ~93.1% overall (2015–2025).

## 5. Charging Stations per Model
- **Calculation**: `SUM(Charging Stations)`, sliced by Model
- **Why it matters**: Charging infrastructure is a leading indicator of how well a model's fleet is supported post-sale.
- **Business value**: Flags whether infrastructure investment is proportional to each model's delivery volume.
- **Decision supported**: Infrastructure capital allocation by model line.

## 6. Delivery Reporting Mix (Source Type)
- **Calculation**: `SUM(Estimated Deliveries)`, sliced by Source Type (Estimated (Region), Interpolated (Month), Official (Quarter))
- **Why it matters**: Not all "delivery" figures carry equal certainty — mixing estimated/interpolated numbers with official ones without disclosure risks overstating confidence in the topline number.
- **Business value**: Transparency on data reliability for any figure quoted externally (e.g., investor updates, board reporting).
- **Decision supported**: Prioritizing which regions/periods need official reporting processes rather than estimation.
- **Observed value**: Official (Quarter) accounts for only ~33% of total volume; the remaining ~67% is Estimated or Interpolated.
