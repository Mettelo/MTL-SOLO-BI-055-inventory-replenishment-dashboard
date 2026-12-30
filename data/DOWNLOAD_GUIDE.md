# Download and access guide — MTL-SOLO-BI-055-inventory-replenishment-dashboard

Reviewed 30 December 2026. Start here **before writing any analysis or modelling code**. Use the approved dataset/edition and complete the main README's scope and deliverables; these are acquisition options, not new projects.

## Recommended approach

**Smaller supported route: Standard BACPAC.** Install free local SQL Server Developer (compatible platform) and SSMS, then use Import Data-tier Application for Standard BACPAC. Alternatively restore Standard BAK via Restore Database > Device. The smaller download still requires SQL Server disk space and setup. No verified official flat CSV of these exact two tables was found; do not use an unrelated e-commerce dataset. Run `SELECT h.StockItemID, h.QuantityOnHand, h.ReorderLevel, h.TargetStockLevel, h.LastCostPrice, h.BinLocation, i.StockItemName FROM Warehouse.StockItemHoldings h JOIN Warehouse.StockItems i ON h.StockItemID=i.StockItemID;` and save results as CSV; also retain separately exported holding and stock item inputs for the specified join validation. Check unique StockItemID and 5 source rows. Microsoft source is fictional. If no supported SQL Server installation is possible, request a licensed Mettelo export; do not fabricate inventory rows.

## Download options

| Option | Clickable download or source | Type |
|---|---|---|
| 1 | [Standard BACPAC (61 MB; smaller)](https://github.com/microsoft/sql-server-samples/releases/download/wide-world-importers-v1.0/WideWorldImporters-Standard.bacpac) | File, export or API endpoint |
| 2 | [Standard SQL Server BAK (127 MB)](https://github.com/microsoft/sql-server-samples/releases/download/wide-world-importers-v1.0/WideWorldImporters-Standard.bak) | File, export or API endpoint |
| 3 | [Full Developer edition BAK (127 MB)](https://github.com/microsoft/sql-server-samples/releases/download/wide-world-importers-v1.0/WideWorldImporters-Full.bak) | File, export or API endpoint |
| 4 | [Official release assets](https://github.com/microsoft/sql-server-samples/releases/tag/wide-world-importers-v1.0) | Navigation / alternative |
| 5 | [Microsoft install/restore instructions](https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure) | Navigation / alternative |

Use the file links rather than downloading the entire source repository. Alternatives are publisher sources or official catalogue routes for the **same data** unless the project already states a bounded fallback. They are not interchangeable editions. Do not obtain an unrelated dataset from an unverified repost. Source links/metadata were identified in the publisher listing or prior project source register; constructed ArcGIS exports and binary endpoints have not been end-to-end downloaded in this review. If a link fails, follow its publisher page, record the exact actual file and report unresolved failures. A web crawler being unable to read a binary is not proof it is unavailable in a browser.

## How to save a file (Windows, macOS, Linux)

1. Make `data/raw/` in your local project. Click a direct file link; if it opens a CSV/JSON in the browser, use Save As (not Save Webpage HTML). On GitHub file view use Download raw file; on Hugging Face use a /resolve/ link instead of the preview.
2. If the browser is unreliable, use terminal in repository root. Example (replace URL and extension with the required file; on Windows use curl.exe):

```sh
curl -L --fail --retry 3 -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"
```

For a partial **large** transfer, when server supports byte ranges, use the same URL and destination with `curl -L --fail --retry 3 -C - -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"`. If the server declines Range, retry from scratch; do not append mismatched editions. Check disk space before downloading or unzipping. Streaming/chunking is not a guarantee of reduced network traffic.
3. Confirm the file is not a login page or error HTML. A ZIP should open in an archive utility, ODS/XLSX in Calc/Excel, Parquet with DuckDB/pandas, CSV/JSON with a preview/parser. Record filename, observed size, acquisition date, source revision, hash and actual fields in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
4. Complete the **data readiness gate**: open at least five records or source cells; document grain, actual fields and units, scope, duplicate/missing/suppression checks and counts after filtering. If lookup or join needed, prove the actual key and compare row counts. Do not proceed or hand in a blank dashboard if required data cannot be acquired; inform the reviewer with URL/error and use only a documented equivalent alternative.

## Rights and access

Use [data guidance](README.md) and [source register](SOURCE_REGISTER.md) for licence/attribution. Keep raw source files in local working storage unless redistribution is permitted and approved. The acquisition guide is not a blanket licence or a promise every server is always online. Existing locally bundled archives should be checked against upstream licence and file contents before use. Do not claim a dataset was downloaded or validated until evidence exists.
