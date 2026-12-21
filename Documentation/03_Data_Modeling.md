# Data Modeling

The cleaned input is stored in `Table1` (`A1:M2641`). The calculated `PRODUCT LEFT` column subtracts estimated deliveries from production units for the same row. The workbook includes an embedded Excel Data Model and six PivotTable definitions. The Region and Model slicer definitions each point to the six PivotTables.

The dashboard charts use model, region, year and simulated source type to group the recorded values. This project does not use a Power Query pipeline or custom DAX measures. See [technical notes](08_Technical_Notes.md) for refresh checks and [dashboard guide](05_Dashboard_Explanation.md) for the legacy labels.
