# MTL-SOLO-BI-055 — Inventory Replenishment Dashboard

**Mettelo Solo Project** | Business Intelligence | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
A wholesaler holds stock across products but the supervisor cannot quickly see which stock items have reached their reorder threshold. A compact exception report should support purchasing review without automatically placing orders.

Identify stock items at or below their configured reorder level and quantify indicative replenishment needs using current inventory holdings.

## Business decision
Which items should purchasing staff review first, and what is the indicative shortfall against target?

## Commissioned decision and success outcomes
Give the inventory supervisor a prioritised stock exception list to investigate; do not order stock or claim savings.

**Bounded delivery:** Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Reorder items | Distinct items where on_hand ≤ reorder_level; denominator total tracked eligible items. | Reconcile exactly with independent query; distinguish actual policy from analysis assumption. |
| K2 — Stockouts | Distinct eligible items where on_hand ≤0. | Reconcile exactly; cannot infer days out of stock. |
| K3 — Indicative units | For flagged items sum max(target-on_hand,0). | Exact match independent SQL. |
| K4 — Indicative cost | Sum shortfall × LastCostPrice for valid prices; exclusions counted. | Exact currency minor-unit agreement; label not committed spend. |

These are assignment-level evidence requirements and illustrative pilot targets, not promised performance. The success of the submission is shown by reproducible results, executed checks and a justified decision even if a prototype does not exceed its target.

## Core objectives
1. Export and profile two tables; set one-to-one relationship by stock item ID; reconcile missing names and duplicates.
2. Define reorder flag (quantity on hand <= reorder level, with explicit boundary), stockout flag (quantity <= 0), indicative units to target max(target-current,0) for flagged items; estimate indicative cost using LastCostPrice where valid.
3. Build one dashboard page containing inventory KPIs, flagged items ranked by indicative replenishment requirement, filterable item/bin view, and a review table with underlying quantities.
4. Validate dashboard totals against independent SQL/Excel checks and manually verify at least five items including threshold equality, no stock and sufficient stock where present.
5. Write concise recommendations for stock review and describe data freshness and purchasing factors not included (lead time, active POs, demand).

## Official / published dataset
[Microsoft Wide World Importers SQL Server sample database (fictional wholesale operations)](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure)

Microsoft SQL Server sample repository MIT: https://github.com/microsoft/sql-server-samples/blob/master/license.txt. Preserve license/copyright notices if distributing sample materials; mark data fictional.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Required artefacts (D1–D6)
- **D1:** `data/metadata/SOURCE_MANIFEST.md`, `sql/export.sql`, `docs/01-discovery/requirements.md` — exports, grain, definitions.
- **D2:** `outputs/inventory_report.pbix` or equivalent editable report and `outputs/dashboard.png` — single page with KPI cards and actionable table.
- **D3:** `outputs/reorder_review.csv` and `docs/02-implementation/kpi_dictionary.md` — report-level definitions and ranked records.
- **D4:** `tests/reconcile.sql` or independent workbook + `docs/03-validation/test_results.csv` — exact metric/row evidence.
- **D5:** `docs/04-handover/recommendation.md` — top five review priorities, evidence and three missing decision inputs.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration.

See [deliverable evidence requirements](project/DELIVERABLES.md).

## Recommended stack
SQL Server Express/Developer if supported, SQL, Power BI Desktop (Windows) or free local BI equivalent; CSV export.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Solo contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

- [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md)
- [Success metrics](project/SUCCESS_METRICS.md)
- [Assessment rubric](project/ASSESSMENT_RUBRIC.md)
- [Local build guide](project/LOCAL_BUILD_GUIDE.md)
- [Data source register](data/SOURCE_REGISTER.md)

## Repository identity

Catalogue ID: `MTL-SOLO-BI-055`. Intended canonical repository name: `MTL-SOLO-BI-055-inventory-replenishment-dashboard`. Until the GitHub repository is renamed, its current URL remains valid.

## Solo submission
This repository is the challenge specification. Create your own delivery repository named `MTL-SOLO-BI-055-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No demand forecasting, purchase-order execution, supplier ranking, margin claims or live inventory access. Sample database is fictional.

---
**Mettelo — Built for What’s Next**
