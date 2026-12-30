# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `sql/export.sql`, `docs/01-discovery/requirements.md` — exports, grain, definitions. | R1, AC1 |
| D2 | `outputs/inventory_report.pbix` or equivalent editable report and `outputs/dashboard.png` — single page with KPI cards and actionable table. | R2–R3, AC2 |
| D3 | `outputs/reorder_review.csv` and `docs/02-implementation/kpi_dictionary.md` — report-level definitions and ranked records. | R3–R4, AC3 |
| D4 | `tests/reconcile.sql` or independent workbook + `docs/03-validation/test_results.csv` — exact metric/row evidence. | R4, AC4 |
| D5 | `docs/04-handover/recommendation.md` — top five review priorities, evidence and three missing decision inputs. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`outputs/inventory_report.pbix` or equivalent editable report and `outputs/dashboard.png` — single page with KPI cards and actionable table.

`outputs/reorder_review.csv`: stock_item_id, name, bin, quantity_on_hand, reorder_level, target_stock_level, reorder_flag, shortfall_units, indicative_cost, review_reason. Native `outputs/inventory_report.pbix` or equivalent editable BI artifact plus PNG/PDF export.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`outputs/reorder_review.csv` and `docs/02-implementation/kpi_dictionary.md` — report-level definitions and ranked records.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Reorder items | Distinct items where on_hand ≤ reorder_level; denominator total tracked eligible items. | Reconcile exactly with independent query; distinguish actual policy from analysis assumption. |
| K2 — Stockouts | Distinct eligible items where on_hand ≤0. | Reconcile exactly; cannot infer days out of stock. |
| K3 — Indicative units | For flagged items sum max(target-on_hand,0). | Exact match independent SQL. |
| K4 — Indicative cost | Sum shortfall × LastCostPrice for valid prices; exclusions counted. | Exact currency minor-unit agreement; label not committed spend. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: Item A has 5 on hand, reorder level 5, target 12, last cost £2.50 (illustrative currency). Flag at equality; units=7; cost=17.50. Use actual database currency/units, not assumed GBP.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Give the inventory supervisor a prioritised stock exception list to investigate; do not order stock or claim savings.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
