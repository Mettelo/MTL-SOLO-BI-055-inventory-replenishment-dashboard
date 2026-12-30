# Success outcomes and measurement contract

**Business decision:** Give the inventory supervisor a prioritised stock exception list to investigate; do not order stock or claim savings.

**Tested scope:** Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Reorder items | Distinct items where on_hand ≤ reorder_level; denominator total tracked eligible items. | Reconcile exactly with independent query; distinguish actual policy from analysis assumption. |
| K2 — Stockouts | Distinct eligible items where on_hand ≤0. | Reconcile exactly; cannot infer days out of stock. |
| K3 — Indicative units | For flagged items sum max(target-on_hand,0). | Exact match independent SQL. |
| K4 — Indicative cost | Sum shortfall × LastCostPrice for valid prices; exclusions counted. | Exact currency minor-unit agreement; label not committed spend. |

## Worked calculation (illustrative only)
Item A has 5 on hand, reorder level 5, target 12, last cost £2.50 (illustrative currency). Flag at equality; units=7; cost=17.50. Use actual database currency/units, not assumed GBP.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.