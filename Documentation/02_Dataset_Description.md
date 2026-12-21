# Dataset Description

The public practice dataset contains 2,640 unique Year × Month × Region × Model rows (11 × 12 × 4 × 5) and 12 columns in the raw workbook. There are no missing values in that export. The report workbook adds `PRODUCT LEFT`, a calculated difference, as column 13.

The workbook uses readable names such as `Estimated Deliveries` and `Production Units` for the source's underscored headers. The raw model name `Cybertruck` appears as `CyberTracker` in the dashboard input. If replacing or combining exports, normalize the mapping first. `Source Type` contains `Estimated (Region)`, `Interpolated (Month)` and `Official (Quarter)`; those are simulated labels. Showing a category in the dashboard does not validate source quality. `Charging Stations` has no verified unique site ID or counting period.
