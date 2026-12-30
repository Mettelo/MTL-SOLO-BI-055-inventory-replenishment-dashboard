# Inventory Replenishment Dashboard

**MTL-SOLO-BI-055 · Mettelo Solo Project · Business Intelligence · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

A wholesaler holds stock across products but the supervisor cannot quickly see which stock items have reached their reorder threshold. A compact exception report should support purchasing review without automatically placing orders.

Your task: **Identify stock items at or below their configured reorder level and quantify indicative replenishment needs using current inventory holdings.**

**Who needs your work?** Inventory supervisor at fictional Wide World Importers. At the end, your evidence should help them answer: Which items should purchasing staff review first, and what is the indicative shortfall against target?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Standard BACPAC (61 MB; smaller)](https://github.com/microsoft/sql-server-samples/releases/download/wide-world-importers-v1.0/WideWorldImporters-Standard.bacpac)
- [Standard SQL Server BAK (127 MB)](https://github.com/microsoft/sql-server-samples/releases/download/wide-world-importers-v1.0/WideWorldImporters-Standard.bak)



**Dataset:** [Microsoft Wide World Importers SQL Server sample database (fictional wholesale operations)](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure).

1. Open Microsoft's [WideWorldImporters installation instructions](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure), then the [official sample release](https://github.com/Microsoft/sql-server-samples/releases/tag/wide-world-importers-v1.0).
2. Under Assets, select a **WideWorldImporters OLTP** backup or BACPAC compatible with your SQL Server version/edition; do not use the DW sample. Restore/import following Microsoft instructions. SQL Server Developer is for development/testing, not production.
3. In your SQL client, execute these source extracts and save each as CSV (or connect the BI tool directly):
   ```sql
   SELECT StockItemID, QuantityOnHand, ReorderLevel,
          TargetStockLevel, LastCostPrice, BinLocation
   FROM Warehouse.StockItemHoldings;
   SELECT StockItemID, StockItemName
   FROM Warehouse.StockItems;
   ```
4. If restore is blocked, check edition compatibility and available disk space. Do not substitute invented inventory records; document blockers.

**What to look for:** StockItemID (join), QuantityOnHand, ReorderLevel, TargetStockLevel, LastCostPrice, BinLocation, StockItemName from StockItems. Grain: one stock holding per StockItemID; verify uniqueness. LastCostPrice is indicative last cost, not a committed purchase price.

**Data scope:** Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.

**Licence and attribution:** Microsoft SQL Server sample repository MIT: https://github.com/microsoft/sql-server-samples/blob/master/license.txt. Preserve license/copyright notices if distributing sample materials; mark data fictional. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. Which stock items are at or below reorder level?
2. Which are out of stock, and how many indicative units would bring flagged items to target?
3. Which five items should the inventory manager review first, and what information is missing before buying stock?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Export and understand | Inspect both tables, define item grain, check uniqueness and match StockItemID; identify nulls, unusual targets and actual cost currency/units. |
| 2. Define the KPIs | Flag on-hand ≤ reorder level; stockout ≤ 0; suggested units = positive target minus on-hand for flagged items; estimated cost = units × last cost. |
| 3. Build one dashboard | Create KPI cards, a ranked visual, a filter and item-level exception table. Label suggested units and cost as indicative, not orders. |
| 4. Reconcile independently | Use SQL or a separate workbook to check counts and totals; audit five item rows and filter interactions. |
| 5. Recommend | Select five review priorities, explain the ranking and identify at least three missing inputs (e.g. lead time, open orders, demand). |

**First checkpoint:** You can query both warehouse tables, see a real StockItemID and verify the join cardinality.

**Tools:** SQL Server local developer/test environment and SQL client; Power BI Desktop on Windows or an equivalent BI tool that exports an editable report. A database backup restore requires suitable OS, disk and permissions. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [Microsoft SQL Server samples](https://learn.microsoft.com/en-us/sql/samples/sql-samples-where-are) · [Power BI learning](https://learn.microsoft.com/en-us/training/powerplatform/power-bi).

## 5. What you must submit

- **D1:** `data/metadata/SOURCE_MANIFEST.md`, `sql/export.sql`, `docs/01-discovery/requirements.md` — exports, grain, definitions.
- **D2:** `outputs/inventory_report.pbix` or equivalent editable report and `outputs/dashboard.png` — single page with KPI cards and actionable table.
- **D3:** `outputs/reorder_review.csv` and `docs/02-implementation/kpi_dictionary.md` — report-level definitions and ranked records.
- **D4:** `tests/reconcile.sql` or independent workbook + `docs/03-validation/test_results.csv` — exact metric/row evidence.
- **D5:** `docs/04-handover/recommendation.md` — top five review priorities, evidence and three missing decision inputs.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- Model has no inflated row counts caused by joins; source total and item count reconciled.
- KPI definitions include boundary, units, exclusions and cost meaning.
- Report has actionable item-level review table and correct filter behaviour.
- At least five item-level validations and one independent aggregate validation recorded.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** Reorder items; Stockouts; Indicative units; Indicative cost. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** Item A has 5 on hand, reorder level 5, target 12, last cost £2.50 (illustrative currency). Flag at equality; units=7; cost=17.50. Use actual database currency/units, not assumed GBP.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-BI-055-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No demand forecasting, purchase-order execution, supplier ranking, margin claims or live inventory access. Sample database is fictional.

---
**Mettelo — Built for What’s Next**
