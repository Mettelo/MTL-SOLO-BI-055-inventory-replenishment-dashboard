# Requirements traceability

| Requirement (MUST) | Deliverable | Acceptance gate | Domain test / evidence |
|---|---|---|---|
| R1 Restore/export StockItemHoldings and StockItems; prove source grain, join relationship and unmatched rows. | D1 | AC1 | T1 plus observed result |
| R2 Define stock count, stockout, reorder flag, target shortfall and indicative replenishment cost explicitly. | D2 | AC2 | T2 plus observed result |
| R3 Build single-page interactive report with item/bin filter and sort by shortfall or cost, show snapshot status and definitions. | D2 | AC2 | T3 plus observed result |
| R4 Independently validate five item records and two aggregate calculations using SQL or spreadsheet separate from report measures. | D3 | AC3 | T4 plus observed result |
| R5 Produce a review list of top five items with reasons, caveats and missing procurement evidence. | D5 | AC5 | T5 plus observed result |

D4 must include all T1–T5 executed evidence, D6 indexes final commit and reviewer access. Add any approved deviation and affected metrics, artefacts and tests.