# Project Brief — MTL-IND-BI-005

## 1. Business context
A wholesaler holds stock across products but the supervisor cannot quickly see which stock items have reached their reorder threshold. A compact exception report should support purchasing review without automatically placing orders.

## 2. Problem statement
Identify stock items at or below their configured reorder level and quantify indicative replenishment needs using current inventory holdings.

## 3. Primary user and decision
Inventory supervisor at fictional Wide World Importers.

Which items should purchasing staff review first, and what is the indicative shortfall against target?

## 4. Data scope and grain
Microsoft Wide World Importers SQL Server sample database (fictional wholesale operations) — [source](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure).

Download the compatible WideWorldImporters OLTP backup/BACPAC using the Microsoft page, restore with free SQL Server Developer/Express as supported, then export Warehouse.StockItemHoldings and Warehouse.StockItems as CSV using a query. Schema: https://github.com/microsoft/sql-server-samples/blob/master/samples/databases/wide-world-importers/wwi-ssdt/wwi-ssdt/Warehouse/Tables/StockItemHoldings.sql. Use only these two tables; a full server is not required after export.

StockItemID (join), QuantityOnHand, ReorderLevel, TargetStockLevel, LastCostPrice, BinLocation, StockItemName from StockItems. Grain: one stock holding per StockItemID; verify uniqueness. LastCostPrice is indicative last cost, not a committed purchase price.

## 5. Required work
### 1. Work package 1
Export and profile two tables; set one-to-one relationship by stock item ID; reconcile missing names and duplicates.

### 2. Work package 2
Define reorder flag (quantity on hand <= reorder level, with explicit boundary), stockout flag (quantity <= 0), indicative units to target max(target-current,0) for flagged items; estimate indicative cost using LastCostPrice where valid.

### 3. Work package 3
Build one dashboard page containing inventory KPIs, flagged items ranked by indicative replenishment requirement, filterable item/bin view, and a review table with underlying quantities.

### 4. Work package 4
Validate dashboard totals against independent SQL/Excel checks and manually verify at least five items including threshold equality, no stock and sufficient stock where present.

### 5. Work package 5
Write concise recommendations for stock review and describe data freshness and purchasing factors not included (lead time, active POs, demand).

## 6. Technology and delivery constraints
SQL Server Express/Developer if supported, SQL, Power BI Desktop (Windows) or free local BI equivalent; CSV export. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No demand forecasting, purchase-order execution, supplier ranking, margin claims or live inventory access. Sample database is fictional.

## 8. Definition of success
- Model has no inflated row counts caused by joins; source total and item count reconciled.
- KPI definitions include boundary, units, exclusions and cost meaning.
- Report has actionable item-level review table and correct filter behaviour.
- At least five item-level validations and one independent aggregate validation recorded.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
