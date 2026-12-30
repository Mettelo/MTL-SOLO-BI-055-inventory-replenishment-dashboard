# Data and resource register

**S1:** Microsoft Wide World Importers SQL Server sample database (fictional wholesale operations)

**Publisher landing page:** https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure

**Verified resource locator / file instructions:** https://learn.microsoft.com/en-us/sql/samples/wide-world-importers-oltp-install-configure and https://github.com/Microsoft/sql-server-samples/releases/tag/wide-world-importers-v1.0; table schema in Microsoft repo; MIT sample licence. Fictional source, not live wholesaler.

**Published rights/attribution:** Microsoft SQL Server sample repository MIT: https://github.com/microsoft/sql-server-samples/blob/master/license.txt. Preserve license/copyright notices if distributing sample materials; mark data fictional.

**Required input / bounded scope:** Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.

Download the compatible WideWorldImporters OLTP backup/BACPAC using the Microsoft page, restore with free SQL Server Developer/Express as supported, then export Warehouse.StockItemHoldings and Warehouse.StockItems as CSV using a query. Schema: https://github.com/microsoft/sql-server-samples/blob/master/samples/databases/wide-world-importers/wwi-ssdt/wwi-ssdt/Warehouse/Tables/StockItemHoldings.sql. Use only these two tables; a full server is not required after export.

## Acquisition control
Master documentation records publisher/resource information, not validation of local bytes. Participant must record resolved file URL or repository revision, actual file size, SHA-256 (archive and extracted member(s) where applicable), retrieval UTC date, encoding/schema, row count, dates, license notice, credit, source selection, and any conflicting terms in [source manifest](metadata/SOURCE_MANIFEST.md). Generated datasets require seed/version and generated file hashes. Use the actual verified upstream terms; do not redistribute if unclear. Third-party licence does not imply endorsement. Raw files should remain local or sourced directly; do not bundle without file-specific licence review.

## Change control
Unexpected source schema, changed bytes or licensing uncertainty: stop, document source/version change and affected outputs; use only stated fallback or obtain approval. No unsupported datasets. Test fixtures may be authored for logic checks and must be labelled; never represent them as observed source rows.

No paid data source is required. Internet may be needed for initial download. Exact source files, permissions and local execution are not yet certified by this register.