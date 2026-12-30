# Required Deliverables

## D1 — Source assessment and problem framing
Complete `docs/01-discovery/README.md` with the problem, stakeholder decision, source provenance, grain, selected scope, field mapping, baseline/metrics and assumptions. Record source snapshot and licence in `data/metadata/SOURCE_MANIFEST.md`.

## D2 — Core implementation
- **D2.1:** One-page interactive Power BI report or free equivalent with exception table.
- **D2.2:** KPI dictionary, model diagram and independent reconciliation.
- **D2.3:** One-page purchasing review memo.

Implementation files go in `src/`, `analysis/` or `outputs/` as appropriate. Preserve reproducible setup/run instructions and configuration in `docs/02-implementation/README.md`. Do not provide screenshots alone where executable code or an editable BI file is relevant.

## D3 — Testing, validation and evidence
- Model has no inflated row counts caused by joins; source total and item count reconciled.
- KPI definitions include boundary, units, exclusions and cost meaning.
- Report has actionable item-level review table and correct filter behaviour.
- At least five item-level validations and one independent aggregate validation recorded.

Place test code or validation queries in `tests/` where appropriate. Document checks, expected vs actual results, pass/fail status, evidence links and limitations in `docs/03-validation/README.md`. Never fabricate results.

## D4 — Handover and decision recommendation
Summarise the answer to: Which items should purchasing staff review first, and what is the indicative shortfall against target?

Provide a concise decision-focused handover in `docs/04-handover/README.md`: 2–3 supported findings, actions/next questions, known risks, setup and reproducibility instructions. For BI include the native report file if shareable and screenshots/export; for engineering and AI include runnable code and evaluation outputs.

## D5 — Final individual submission
Complete `submission/FINAL_SUBMISSION.md`, record meaningful Git history and tag the delivered version. Submit the repository URL with reviewer access.
