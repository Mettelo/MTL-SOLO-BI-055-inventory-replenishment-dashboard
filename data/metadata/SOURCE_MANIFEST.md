# Source Manifest and Data Dictionary

## Provenance
Recommended source: Microsoft Wide World Importers SQL Server sample database (fictional wholesale operations)

Landing URL: https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure

Published terms: Microsoft SQL Server sample repository MIT: https://github.com/microsoft/sql-server-samples/blob/master/license.txt. Preserve license/copyright notices if distributing sample materials; mark data fictional.

Complete for each file or generated extract:

| Publisher | Exact file URL / generator version | File / table | Version / period | Retrieval date (UTC) | Bytes / SHA-256 | Source rows | Retained rows | Licence and attribution |
|---|---|---|---|---|---|---:|---:|---|
| | | | | | | | | |

## Scope and field mapping
Expected concepts (verify exact source headers): StockItemID (join), QuantityOnHand, ReorderLevel, TargetStockLevel, LastCostPrice, BinLocation, StockItemName from StockItems. Grain: one stock holding per StockItemID; verify uniqueness. LastCostPrice is indicative last cost, not a committed purchase price.

| Actual source column | Meaning | Type/unit | Missing/invalid rule | Target column | Transformation |
|---|---|---|---|---|---|
| | | | | | |

## Selection and lineage
- Source grain:
- Stable identifier or selection rule:
- Cohort, time period or fixed random seed:
- Source-to-output lineage (commands and paths):
- Known revisions/schema changes/coverage:
- Author and licence notices carried forward:
