# Local build and reproducibility guide

## Recommended workflow
Restore compatible SQL Server sample locally (Developer/Express where supported). Export two named tables using SQL query, not screenshots; record original sample release and export query. Load into Power BI Desktop (Windows) or free alternative; implement measures using current snapshot. Deliver native file and export; avoid paid Power BI Service.

## A practical two-week schedule
Day 1–2: verify source terms, record source freeze, profile and approve fixed scope. Day 3–5: implement R2–R3 and verify core artefact. Day 6–8: evaluate/validate T1–T5, reconcile K1–K4; remaining days: fix critical defects, clean rerun and complete sponsor recommendation. No new infrastructure requirements.

## Participant run contract
Record OS, local hardware where relevant, Python/runtime and exact dependency versions after testing (do not fabricate version pins). In your delivery README document exact commands or GUI steps for source acquire/restore, setup, transform/train/load, produce outputs, test/reconcile and reproduce/refresh. If script-based, include a command that runs the core task from the approved input/config and a separate evaluation/check command. Free equivalents allowed if all evidence reproduced.

## Output contract
`outputs/reorder_review.csv`: stock_item_id, name, bin, quantity_on_hand, reorder_level, target_stock_level, reorder_flag, shortfall_units, indicative_cost, review_reason. Native `outputs/inventory_report.pbix` or equivalent editable BI artifact plus PNG/PDF export.

## Recovery
Missing input or incompatible schema: fail visibly, record error, recheck source and approved fallback. Do not overwrite raw files. Fix calculation/validation defects and rerun affected output. For model projects do not tune on held-out results; if changes follow review, declare post-test revision and new evaluation as appropriate. Record runtime actually observed, not promised service levels.