# Dashboard Explanation

![Dashboard Overview](../Dashboard/dashboard_overview.png)

The final dashboard lives on the sheet `العرض النهائي` ("Final Display") and is built from six PivotCharts plus two slicers, all sharing the same Data Model cache so that every panel updates together when a slicer is changed.

## Layout & Panel-by-Panel Rationale

### Left rail — Slicers (Region, Model)
- **Why this visualization**: Slicers, not dropdown filters, were chosen because they show all available categories at a glance (with unavailable ones greyed out after a cross-filter) — better for a dashboard meant to be scanned quickly by a non-technical stakeholder.
- **Insight provided**: Lets a manager instantly isolate "how does the Middle East look" or "how is CyberTracker performing" without editing any pivot.
- **Business action**: Enables self-service filtering during a live review meeting instead of requesting a re-cut of the data.

### Inventory Trend Over Years (line chart)
- **Why this visualization**: A line chart is the correct choice for an 11-year time series — it makes the flat, stable trend immediately visible (as opposed to a bar chart, which would visually exaggerate small year-to-year swings).
- **Insight provided**: Confirms inventory build has stayed in a tight band (~166K–183K/year) with no runaway growth.
- **Business action**: Supports a "no intervention needed" conclusion for supply-chain leadership, while flagging the band as the baseline to monitor against.

### Sales Growth (Estimated Deliveries vs. Production Units, dual-line)
- **Why this visualization**: Two lines on one chart let deliveries and production be compared directly, year by year, without needing to compute the gap separately.
- **Insight provided**: Production consistently tracks above deliveries by a small, stable margin (the fulfillment rate).
- **Business action**: Confirms the current production plan does not need re-balancing.

### Models Sales (3D column chart)
- **Why this visualization**: A column chart is the standard choice for comparing a small number of discrete categories (5 models) by a single summed metric.
- **Insight provided**: Model S and Model 3 lead in cumulative deliveries; CyberTracker trails as the newest line.
- **Business action**: Supports model-level sales target discussions.

### Production Unit (pie chart)
- **Why this visualization**: A pie chart communicates each model's *share* of total production — a part-to-whole question — more intuitively than a bar chart would.
- **Insight provided**: Production is fairly evenly split across the five models (roughly 19–21% each).
- **Business action**: Confirms no single model is over- or under-indexed in manufacturing allocation.

### Charging Stations (bar chart)
- **Why this visualization**: A horizontal bar chart handles the model-name labels cleanly and keeps the comparison focus on magnitude.
- **Insight provided**: Charging infrastructure is distributed roughly in line with each model's delivery share.
- **Business action**: Supports infrastructure teams confirming that station rollout isn't lagging behind any specific model line.

### Source Type (3D column chart)
- **Why this visualization**: A column chart clearly shows the size difference between the three delivery-reporting categories.
- **Insight provided**: "Official (Quarter)" figures are a minority of the total (~33%) — most volume is estimated or interpolated.
- **Business action**: Prompts a discussion on prioritizing official reporting processes for higher-confidence external reporting.

## Interaction Model

1. A stakeholder selects one or more items in the **Region** or **Model** slicer.
2. All six PivotCharts and their underlying PivotTables recalculate immediately (single Data Model cache, no manual refresh needed unless the raw source data changes).
3. Clearing the slicer selection returns to the global (all-region, all-model) view shown in the screenshot above.
