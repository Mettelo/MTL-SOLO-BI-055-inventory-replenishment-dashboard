# Business Case Study — Inventory Replenishment Dashboard

## Simulated commission
Inventory supervisor at fictional Wide World Importers.

A wholesaler holds stock across products but the supervisor cannot quickly see which stock items have reached their reorder threshold. A compact exception report should support purchasing review without automatically placing orders.

**Problem:** Identify stock items at or below their configured reorder level and quantify indicative replenishment needs using current inventory holdings.

**Sponsor decision:** Give the inventory supervisor a prioritised stock exception list to investigate; do not order stock or claim savings.

## How the finished work will be used
The sponsor needs evidence to decide, not a generic dashboard, model or prototype demonstration. The project must produce two wideworldimporters warehouse tables only, one inventory snapshot, one dashboard page with kpi cards, ranked chart, filter and item-level exception table. The reviewer should be able to trace a reported figure or recommendation to an artefact and specific observed data. The case is fictional; the source data is separately identified as public or synthetic by its provider.

## Stakeholder needs and decision boundaries
| Stakeholder (simulated role) | Need | Evidence / guardrail |
|---|---|---|
| Primary user | Clear answer to commissioned problem | D3 outputs and K1–K4 with units, scope and denominators |
| Delivery practitioner (solo participant) | Manageable reproducible workflow | D1–D2 frozen inputs, model/data/code and documented choices |
| Operational sponsor | Actionable evidence and uncertainty | D5 recommendation, one next step and one condition preventing roll-out |
| Mettelo reviewer | Verify quality without relying on screenshots | D4 executed tests and D6 final-commit evidence index |

## Scenario / interpretation example
Item A has 5 on hand, reorder level 5, target 12, last cost £2.50 (illustrative currency). Flag at equality; units=7; cost=17.50. Use actual database currency/units, not assumed GBP.

Illustrative values are not findings and must not enter production data or final results. Use the existing source dataset for analysis; lightweight test fixtures are permitted only to test logic and must be labelled.

## Scope and limits
Two WideWorldImporters warehouse tables only, one inventory snapshot, one dashboard page with KPI cards, ranked chart, filter and item-level exception table.

No demand forecasting, purchase-order execution, supplier ranking, margin claims or live inventory access. Sample database is fictional.

No invented client value, financial benefits, deployed impact or business testimonials. State what remains unknown and what evidence would be needed next.