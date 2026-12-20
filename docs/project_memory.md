# Project Memory — RCM Analytics Dashboard

This document preserves durable project context and decisions so future work can continue without reopening earlier conversations. It combines the current repository with relevant Codex conversation history reviewed on 2026-12-15. It is guidance, not a substitute for validating business definitions with the user's organization.

## Project purpose

Build a professional, portfolio-ready Revenue Cycle Management (RCM) analytics project that demonstrates how an RCM specialist can use data to find revenue leakage, explain delays and denials, prioritize accounts, and recommend operational action. The intended career direction includes healthcare data analyst work. The current deliverable is a Power BI dashboard backed by a documented, reproducible synthetic claims dataset.

The work should answer practical questions: what was billed, collected, adjusted or written off; what is denied and why; which payers or service areas are driving issues; how long payment takes; what open A/R is aging or approaching timely-filing risk; and which actions may improve the outcome.

## Project boundaries and data integrity

- The repository's RCM dataset is synthetic. Never describe its findings as real organizational performance or real payer contract behavior.
- Payer and facility names in the synthetic project are illustrative labels. Filing limits and other assumptions are simplified simulation inputs, not contract guidance.
- Keep other healthcare workbooks and their issues separate from this repository's dataset. In particular, a prior review of a different claims workbook found identity conflicts, possible duplicate claims/payments, invalid or inferred clinical codes, malformed values, and dates requiring source confirmation. Those findings are not evidence of defects in `data/RCM_Claims_Dataset.xlsx`.
- Preserve source values and auditability. Apply automatic cleanup only where the intended correction is unambiguous. Flag uncertain dates, amounts, identities, payment matches, duplicates, and clinical codes for review against source records or an authoritative reference. Do not infer clinical facts from patterns.
- Protect patient data. Use synthetic or approved de-identified data for portfolio work; do not publish PHI.

## Current repository baseline

- 6,000 synthetic claims, one row per claim, covering Jan 2025–Oct 2026; reporting cut-off 2026-10-31.
- `Claims` fact table plus nine dimensions in a star schema, with a corresponding Excel workbook, validation sheet, data dictionary, and Python generator.
- Monetary reconciliation rule per claim: billed = payer paid + patient paid + contractual adjustment + write-off + outstanding A/R.
- The current Power BI deliverable has four pages: Executive Summary, Denials, A/R Aging, and Recommendations. Earlier planning discussed a fifth productivity/follow-up page and an optional claim-detail page; include them only if the source has reliable owner/activity or claim-level fields and they support a real decision.
- Built-in simulation patterns are documented in the README and generator. For exploratory or portfolio presentation, clearly distinguish planted patterns from independently discovered findings.

## Dashboard design principles

- Design each page around a decision, with a clear hierarchy: headline measures, trend/comparison, then drillable detail.
- Keep slicers relevant to the question, such as date, payer/type, facility, department or service line. Add drill-through or detail only where it helps investigate an outlier.
- Use consistent titles, period labels, units, restrained colors, readable labels, tooltips/definitions and deliberate navigation. Avoid charts that do not change a decision.
- Executive Summary: key collection, denial and A/R indicators; monthly trend; payer/facility comparison; useful filters.
- Denials: denial rate and amount, reason Pareto, payer/service line patterns, preventability and appeal outcomes.
- A/R Aging: open balance by aging bucket and payer, largest balances, and timely-filing exposure.
- Recommendations: tie each action to a measured finding; state a plausible owner and expected operational impact. Do not present a recommendation as proven impact without evidence.
- A/R Days, clean-claim rate, first-pass resolution, productivity, and team-level measures require suitable fields and organization-approved definitions. Do not manufacture them from incomplete data or compare staff without context.

## Metric and modeling discipline

- Define each KPI's numerator, denominator, grain, inclusion rules, and as-of date. Claim-level denial rate and line-level denial rate are different measures.
- Treat the repository's KPI definitions and DAX examples as project conventions, then reconcile them with the intended organization before making operational comparisons. For example, the documented denial rate excludes Self-Pay; net collection rate is calculated on closed accounts; appeal success excludes pending appeals.
- Use explicit DAX measures and a star schema. Keep dimension relationships many-to-one and single-direction into the fact table. Do not create a relationship between `Dim_Provider` and `Dim_Department`; both relate through `Claims`.
- Mark the date table and sort month names by month number and aging labels by the helper sort key.
- Set every `*_USD` field to fixed decimal/currency in Power Query/Power BI. An earlier project issue showed whole-number inference silently rounded amounts; reconcile model outputs with Excel Validation.
- Keep account status and A/R aging tied to the reporting cut-off, not today's date, when reproducing the current dataset.

## Tool roles

### Excel

Use Excel for source review, controlled manual exception handling, lookup/mapping tables, reconciliation, and transparent validation formulas. Preserve an untouched source copy. Use tables and consistent field types; keep identifiers/codes as text where leading zeros or formatting matter. Use formulas such as `XLOOKUP` (or exact-match `VLOOKUP` for compatibility), `IF`, `SUMIFS`, `COUNTIFS`, `AND`, `OR`, `NOT`, and text cleanup functions (`LEFT`, `RIGHT`, `MID`, `CONCAT`, `TEXTJOIN`, `SUBSTITUTE`, `TRIM`, `CLEAN`) when they clarify a repeatable task. Formula argument separators and translated function names depend on the user's Excel locale. The user benefits from practical, copy-ready examples and clear English/Spanish function-name equivalents when relevant.

### Power Query and Power BI

Use Power Query for repeatable cleaning, type conversion, profiling, and separating exceptions for review. Keep transformation steps explainable. Use Power BI for the semantic model, explicit DAX, interactive visuals, drill-through, and presentation. Validate counts, totals, samples, and each KPI against the Excel source/Validation sheet before relying on a visual.

### Python

Use Python (currently pandas, NumPy and openpyxl) for reproducible synthetic-data generation and repeatable workbook/CSV preparation. Keep seed and assumptions explicit, document outputs and business rules, and add deterministic sanity checks for uniqueness, types, valid ranges and the monetary identity. Python can profile larger files and produce exception reports, but uncertain corrections still need source confirmation. Do not silently mutate source data.

## Lessons already established

- Profile the full dataset, not only a preview, before judging quality.
- Normalize category spelling/case with a documented mapping table; do not merge records solely because names look similar.
- A repeated patient/date/procedure/amount is a duplicate candidate, not proof: compare claim/payment identifiers and preserve both rows pending confirmation.
- Payment greater than billed, negative stay, malformed date, truncated procedure code, or odd postal code requires investigation; avoid arbitrary fixes.
- Aging should reflect open balances and the agreed cut-off. Paid/closed claims must not inflate open A/R aging.
- Validate clinical code formats/versions against the applicable official code set and provider documentation; a syntactically plausible code is not proof that the service was documented.
- Clear metric definitions and reconciliation are more important than adding more visuals.

## Recommended workflow for future changes

1. Confirm the dataset, grain, audience, business question, and reporting cut-off.
2. Inspect the source and dictionary; profile types, blanks, uniqueness, ranges, and reconciliation rules.
3. Separate safe, repeatable transformations from exceptions requiring human/source review.
4. Update Python generation or Power Query steps and document assumptions; do not edit generated outputs by hand without recording why.
5. Refresh Excel validation and reconcile the Power BI model/measures to it.
6. Build or revise visuals around decisions and findings, and tie recommendations to evidence.
7. Update the data dictionary, changelog, README, and this memory when a durable project decision changes.

## Conversation sources reviewed

Relevant history included: initial professional RCM dashboard planning; advice on model/page structure and KPI choices; review and cleanup of separate synthetic/raw healthcare claim workbooks; Excel lookup, conditional logic, aggregation, text-cleaning and copy-ready formula explanations; and RCM role context covering claim submission/correction/follow-up, rejection and denial management, appeals, Medicare follow-up, payment posting, Epic/EHR, CPT, ICD-10 and HCPCS. This repository's README, data dictionary, dataset changelog, generator, theme and git history were also reviewed.

