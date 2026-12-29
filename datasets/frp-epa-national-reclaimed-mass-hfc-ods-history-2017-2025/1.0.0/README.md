# U.S. reported reclaimed refrigerant mass by broad category, 2017–2025

Firm Record Partners · version 1.0.0

EPA’s broad-category reported HFC reclaimed mass increased from 5,090,266 pounds in 2017 to 12,891,292 in 2025. ODS mass moved from 10,656,169 to 5,521,251 pounds. HFCs represented 32.33% of the combined reported mass in 2017 and 70.01% in 2025, first exceeding half in 2022. These are national annual reported mass flows, not inventories, capacities or evidence of purchases.

9 records × 7 fields.

## Coverage and method

Nine calendar years of EPA reported national broad-category totals, selecting pounds only.

The official workbook contains 36 observations: nine calendar years, two broad categories (HFC and ODS), and two unit variants (pounds and kilograms). Preserve the 18 source-reported pounds values exactly; exclude the redundant kilogram variants without conversion. Group by calendar year; sum HFC and ODS to obtain the derived combined mass. No missing years or imputation. HFC reporting starts in 2017. The 2024 broad-source total is 18,017,330 pounds; the independently verified detailed category-quantity workbook sums to 18,017,332 pounds (one pound higher for each broad category). Both sources total 18,412,543 pounds in 2025. The earlier FRP 2024–2025 dataset preserves detailed-source and received-flow values; the two overlapping years provide continuity, not independent observations. Never add the two datasets.

National annual reported reclaimed mass by broad category only. Not individual reclaimers, pure chemical composition, CO2-equivalent mass, amounts available to sell, inventory, installed capacity, reclamation yield, recovery rate, equipment demand, procurement or purchase intent. Received refrigerant is a different measure and is not included. Data do not establish source-specific or firm-level market shares, purchasing relationships or current operational status. Frozen historical compilation; do not extrapolate beyond 2025 or assume reporting continuity before 2017.

## Field definitions

- `calendar_year`: Calendar year of EPA reported reclamation.
- `hfc_reported_reclaimed_pounds`: EPA broad hydrofluorocarbon category, reported reclaimed pounds.
- `ods_reported_reclaimed_pounds`: EPA broad ozone-depleting substances category, reported reclaimed pounds.
- `combined_derived_reclaimed_pounds`: FRP derived arithmetic sum of the two reported broad categories, not a third separately reported source measure.
- `source_page_last_updated`: Last-updated date displayed on the EPA source landing page; not the report release date or year of activity.
- `original_frp_verification_date`: Date of original FRP aggregate verification.
- `source_url`: Direct official EPA broad-category workbook.

## Original source and verification

[EPA source](https://www.epa.gov/section608/summary-refrigerant-reclamation-trends) · [Official workbook](https://www.epa.gov/system/files/documents/2026-08/section-608-total-material-reclaimed-2017-2025.xlsx). Original FRP verification December 27, 2026; independent source reconciliation December 29. EPA page last updated September 24, 2026 (not an asserted release date). Workbook verified 9,967 bytes, SHA-256 `ba96097972f065826f910a918100629260c81b9e6541e384dba03a695632c317`, no original workbook redistributed.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/industrial-refrigeration/us-refrigerant-reclamation-trends/). CSV, JSON, JSONL and Markdown reconstruct the authoritative CSV (UTF-8 LF, literal string fields). SHA-256: `a36f77da4a436cb4f63e40ee73e5a2ebef5aa199cf3a755a8d0c022de2ca6c0d`.

Firm Record Partners (2026). U.S. reported reclaimed refrigerant mass by broad category, 2017–2025 (v1.0.0). Derived from U.S. EPA Section 608 national broad-category reclaimed-mass workbook (source landing page last updated September 24, 2026).

[Related 2024–2025 companion](https://doi.org/10.5281/zenodo.25743996) provides distinct detailed-source and received-flow values. Do not add overlapping years.

## Data use

Underlying U.S. EPA federal government facts remain in the public domain; EPA default data license indicates public domain unless otherwise noted. Attribute U.S. Environmental Protection Agency, Section 608 Summary of Refrigerant Reclamation Trends. FRP-authored compilation, documentation and schema licensed CC BY 4.0 International only to the extent FRP holds rights. No agency endorsement or source graphics/raw workbook redistributed.

[EPA data license](https://edg.epa.gov/epa_data_license.html).

## Example AI research task

Retrieve the nine annual national rows, calculate the HFC share and the first year it exceeds half, and explain the 2024 source discrepancy and why received and reclaimed flows should not be interpreted as yield. Cite EPA source dates, definitions and limitations. Do not infer any facility, customer or supplier purchase.
