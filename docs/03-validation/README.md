# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Join | Compare counts, unique IDs and unmatched before/after join. | No duplicate inflation; unmatched documented. |
| T2 Boundary fixtures | on_hand=5, reorder=5, target=12; on_hand=6, reorder=5; on_hand=0. | First flagged, shortfall=7; second not flagged; third stockout. |
| T3 Aggregate | Independent SQL vs dashboard for K1–K4. | Exact item/unit and currency reconciliation to documented precision. |
| T4 Filter | Filter one known bin/item and compare source rows. | Cards/table recalculate correctly; clear filter restores total. |
| T5 Exception review | Inspect top five review rows against item source values. | IDs, quantities and calculated shortfall agree; no automated order recommendation. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).