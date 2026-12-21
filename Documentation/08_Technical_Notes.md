# Technical Notes

- The `.xlsx` report package contains `Table1`, an embedded Excel Data Model, six PivotTable definitions, chart definitions and two slicer caches. Both slicer caches name all six pivots. The sample workbook does not contain VBA.
- `Table1` spans `A1:M2641`. The calculated column is `Production Units - Estimated Deliveries` via structured references. Unlike the dashboard's legacy inventory label, this is a period flow difference.
- The workbook is preserved as created. Use desktop Excel with Data Model support to test refresh and slicer interaction; package inspection does not prove that refresh worked. Make a copy, update the structured source table, run **Data → Refresh All**, and reconcile unfiltered totals and a known Region × Model filter before saving.
- The `Cybertruck` source value maps to `CyberTracker` in the embedded table. Chart and tab labels stay in their original languages. See the [dashboard guide](05_Dashboard_Explanation.md) for the current metric meanings.
