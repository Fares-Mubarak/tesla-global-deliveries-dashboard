# Handover Recommendations

1. Label the data as simulated and define each metric beside its visual. Replace the inventory and growth labels before operational reuse.
2. Reconcile the row count, distinct data grain, production and delivery totals before and after refresh. Check the ratio with ratio-of-sums, not an average of per-row ratios.
3. Keep a small mapping table for source and model labels so upstream renames do not split a category.
4. Verify station identifiers, dates and geographic coverage before producing an infrastructure KPI. Use real sourced data for operational decisions.
