# U.S. mine labor-hours threshold sensitivity, 2024–2025

Firm Record Partners · version 1.0.0

Both sensitivity versions produce 94 initial Q1 flags. Of 92 Q2-comparable flags, 35 (38.04%) are below the lower 125% Q2 threshold and 57 (61.96%) meet it. The other two initial flags remain untestable. The estimates describe persistence of a reporting threshold only, not accuracy in predicting a purchase.

2 records × 11 fields.

## Coverage and method

Selected historical national eligibility cohort; 6,865 available-numeric and 6,864 strict complete-case IDs. Not additive. Full archive 2,761,531 quarterly reporting rows / 36,025 historical IDs; 2025 rows 92,595 and 2026 Q1–Q2 rows 46,099, not extrapolated.

Historical selected national cohort. Eligibility: 2024 Q1 observed reported hours at least 1,000; 2025 Q1 observed. Initial flag: 2025 Q1 at least 150% of 2024 Q1 and at least 5,000 additional hours. Later comparison requires 2024 and 2025 Q2 observed and 2024 Q2 at least 1,000 hours; lower threshold is 2025 Q2 at least 125% of 2024 Q2. Available-numeric version sums available numeric source values, no zero imputation. Strict complete-case excludes mines with any missing reported hour value across the four comparison quarters. Four missing source-hour fields (two 2025 Q1, two 2025 Q2) affect one unflagged mine; neither flagged cohort changes. Both versions overlap and must never be added. The lower Q2 threshold differs from the Q1 flag rule.

Selected historical reporting cohort, not a representative census of active mines. No purchase outcomes were tested: 35/92 is not a false-positive rate, 57/92 not a confirmed restart/expansion rate. Reporting changes are not verified current activity, facility capacity, procurement, spend, supplier opportunity or purchasing intent. No individual IDs, actual hours, mine or operator names, locations, worker data or raw source records are included. No future refresh promised.

## Field definitions

- `sensitivity_version`: Sensitivity analysis version; overlapping cohorts, do not sum.
- `eligible_mine_count`: Distinct historical mine IDs eligible under the version-specific rules.
- `not_flagged_count`: Eligible IDs not meeting both Q1 flag rules.
- `flagged_count`: Eligible IDs meeting both Q1 flag rules.
- `q2_comparable_flagged_count`: Flagged IDs with both Q2 values observed and baseline Q2 at least 1,000 hours.
- `q2_untestable_flagged_count`: Flagged IDs not meeting Q2 comparability; no result imputed.
- `below_lower_q2_threshold_count`: Comparable flagged IDs below 125% of baseline Q2 hours.
- `met_lower_q2_threshold_count`: Comparable flagged IDs at or above 125% of baseline Q2 hours.
- `archive_publication_date`: Publication date of archive v81.0.0, not date of activity.
- `original_aggregate_verification_date`: Date of original independent aggregate verification, not an operating-status observation date.
- `source_url`: Original archived government facts source landing page.

## Original source and verification

[MSHA via Catalyst PUDL archive](https://zenodo.org/records/23094854). Original quarterly ZIP 53,902,363 bytes, SHA-256 `4fa86737661eeee1aa9eea16b39614aba961a1920abf471761424b9613b1e960`, MD5 `d49973255d8ecd100c764ab0cc6b2169`; aggregate originally independently verified Dec26 2026, re-reconciled from preserved aggregate receipt Dec29, no raw file redistributed.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/factory-expansion/mine-labor-hours-purchasing-signals/). CSV, JSON, JSONL and Markdown reconstruct the exact authoritative CSV (UTF-8 LF, raw string fields). SHA-256: `ae0f628301a70c69183af2d4a4a8eae572c3fd93def2db807dc8d6c9be21d178`.

Firm Record Partners (2026). U.S. mine labor-hours threshold sensitivity, 2024–2025 (v1.0.0). Derived from U.S. DOL MSHA records, Catalyst Cooperative PUDL raw archive v81.0.0 (Oct 2, 2026).

## Data use

Underlying federal government facts remain public domain; the Catalyst Cooperative PUDL raw archive v81.0.0 declares other-pd. Attribute U.S. Department of Labor, Mine Safety and Health Administration (MSHA), and Catalyst Cooperative. FRP-authored documentation, schema and original aggregate analysis are licensed CC BY 4.0 International only to the extent FRP holds rights. No agency endorsement, raw archive, source logos or individual records redistributed.

[DOL copyright policy](https://www.dol.gov/general/aboutdol/copyright).

## Example AI research task

Retrieve both sensitivity rows, calculate the share of comparable flags falling below the lower Q2 threshold, compare eligibility counts, and explain the missingness and non-additivity. Preserve archive and verification dates, threshold definitions and source citation. Do not infer mine-level activity or equipment purchasing.
