# Getting started — Inventory Replenishment Dashboard

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- SQL Server local developer/test environment and SQL client; Power BI Desktop on Windows or an equivalent BI tool that exports an editable report. A database backup restore requires suitable OS, disk and permissions.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [Microsoft SQL Server samples](https://learn.microsoft.com/en-us/sql/samples/sql-samples-where-are) · [Power BI learning](https://learn.microsoft.com/en-us/training/powerplatform/power-bi).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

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

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can query both warehouse tables, see a real StockItemID and verify the join cardinality.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Give the inventory supervisor a prioritised stock exception list to investigate; do not order stock or claim savings.
- Bounded scope: Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.
- Required questions:
  - Which stock items are at or below reorder level?
  - Which are out of stock, and how many indicative units would bring flagged items to target?
  - Which five items should the inventory manager review first, and what information is missing before buying stock?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Export and understand
Inspect both tables, define item grain, check uniqueness and match StockItemID; identify nulls, unusual targets and actual cost currency/units.

### Step 2: Define the KPIs
Flag on-hand ≤ reorder level; stockout ≤ 0; suggested units = positive target minus on-hand for flagged items; estimated cost = units × last cost.

### Step 3: Build one dashboard
Create KPI cards, a ranked visual, a filter and item-level exception table. Label suggested units and cost as indicative, not orders.

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Use SQL or a separate workbook to check counts and totals; audit five item rows and filter interactions.

Run and record these project-specific checks:

- **T1 Join:** Compare counts, unique IDs and unmatched before/after join. Expected: No duplicate inflation; unmatched documented.
- **T2 Boundary fixtures:** on_hand=5, reorder=5, target=12; on_hand=6, reorder=5; on_hand=0. Expected: First flagged, shortfall=7; second not flagged; third stockout.
- **T3 Aggregate:** Independent SQL vs dashboard for K1–K4. Expected: Exact item/unit and currency reconciliation to documented precision.
- **T4 Filter:** Filter one known bin/item and compare source rows. Expected: Cards/table recalculate correctly; clear filter restores total.
- **T5 Exception review:** Inspect top five review rows against item source values. Expected: IDs, quantities and calculated shortfall agree; no automated order recommendation.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Select five review priorities, explain the ranking and identify at least three missing inputs (e.g. lead time, open orders, demand).

- D1: `data/metadata/SOURCE_MANIFEST.md`, `sql/export.sql`, `docs/01-discovery/requirements.md` — exports, grain, definitions.
- D2: `outputs/inventory_report.pbix` or equivalent editable report and `outputs/dashboard.png` — single page with KPI cards and actionable table.
- D3: `outputs/reorder_review.csv` and `docs/02-implementation/kpi_dictionary.md` — report-level definitions and ranked records.
- D4: `tests/reconcile.sql` or independent workbook + `docs/03-validation/test_results.csv` — exact metric/row evidence.
- D5: `docs/04-handover/recommendation.md` — top five review priorities, evidence and three missing decision inputs.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

Verify OLTP rather than DW. Restore a compatible edition; report environment blockers. If the cost currency is not documented, label source currency units rather than assuming GBP.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

Item A has 5 on hand, reorder level 5, target 12, last cost £2.50 (illustrative currency). Flag at equality; units=7; cost=17.50. Use actual database currency/units, not assumed GBP.

Your submission should contain your own observed values and a clear decision based on them.
