# Discovery and requirements

Identify stock items at or below their configured reorder level and quantify indicative replenishment needs using current inventory holdings.

Give the inventory supervisor a prioritised stock exception list to investigate; do not order stock or claim savings.

Record source freeze, exact fields and data grain, declared scope: Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.

- R1 Restore/export StockItemHoldings and StockItems; prove source grain, join relationship and unmatched rows.
- R2 Define stock count, stockout, reorder flag, target shortfall and indicative replenishment cost explicitly.
- R3 Build single-page interactive report with item/bin filter and sort by shortfall or cost, show snapshot status and definitions.
- R4 Independently validate five item records and two aggregate calculations using SQL or spreadsheet separate from report measures.
- R5 Produce a review list of top five items with reasons, caveats and missing procurement evidence.

Deliver D1 with source manifest, requirements and documented assumptions before model or implementation selection.