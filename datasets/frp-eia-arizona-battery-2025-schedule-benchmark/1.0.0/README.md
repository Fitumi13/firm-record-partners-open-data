# Arizona battery generators: 2025 reported operating schedule benchmark

Firm Record Partners · version 1.0.0

Of 21 Arizona battery generator records planned for 2025 in the January 2025 EIA-860M report (3,861.8 MW original planned nameplate), nine were reported operating by their original planned month, ten by their original planned quarter, and 15 by year-end in the December report. The three thresholds overlap and must not be added. Original planned nameplate associated with the 15 reported operating by year-end totals 2,426.8 MW; this is not measured delivered capacity.

3 records × 10 fields.

## Coverage and method

January 2025 planned Arizona battery generator records with original planned operating year 2025; 21 distinct Plant ID–Generator ID pairs, 3861.8 MW original planned nameplate.

Select January 2025 Planned tab, reported state AZ, Technology Batteries, original planned operating year 2025. Match the 21 distinct Plant ID–Generator ID pairs once across December Operating, Planned, Retired and Canceled/Postponed sections, excluding PR sections. Compare December reported operating month against original planned calendar month and calendar quarter, or December 2025 year-end. Sum January original planned nameplate values for records meeting the nested thresholds. All 21 matched exactly once; six remained on Planned section at year-end. No missing matches or imputation. This is a joint state-plus-technology historical cohort, not the Arizona all-technology state marginal or national battery technology marginal from the separate year-end tables.

Historical state-level aggregate only. Generators are records, not unique sites, projects, buyers, contracts or companies. A reported operating month is not an independently verified physical commissioning date, contractual deadline, project delivery or current status. Planned nameplate is not delivered capacity, dispatch, availability or purchase value. Nested counts/MW overlap; never sum the rows or add them to overlapping national marginals. No identifiers, exact locations, counterparties, equipment classifications beyond broad battery category, vulnerabilities or present-day grid operation. No individual project predictions or purchasing conclusions.

## Field definitions

- `schedule_threshold`: Inclusive nested threshold based on original January planned date and actual December reported operating month.
- `cohort_generator_count`: Denominator: distinct accepted Arizona planned battery generator records, keyed by Plant ID and Generator ID, intended for 2025 in January report; not number of projects or facilities.
- `cohort_original_nameplate_mw`: Summed January reported original planned generator nameplate MW for the full denominator, not operational capacity.
- `meeting_threshold_generator_count`: Count of cohort generator records with December reported operating month meeting threshold.
- `meeting_threshold_original_nameplate_mw`: Sum of January original planned nameplate MW for generators meeting the threshold, not December operating MW.
- `january_report_vintage`: YYYY-MM vintage on January Form EIA-860M report; not asserted publication date.
- `december_report_vintage`: YYYY-MM vintage on December Form EIA-860M report; not asserted publication date.
- `original_frp_verification_date`: Date of original FRP website aggregate verification; independently reconciled December 29, 2026.
- `january_source_url`: Direct official EIA archive January workbook.
- `december_source_url`: Direct official EIA archive December workbook.

## Original sources and verification

[EIA monthly generator data](https://www.eia.gov/electricity/data/eia860m/) · [January archive](https://www.eia.gov/electricity/data/eia860m/archive/xls/january_generator2025.xlsx) · [December archive](https://www.eia.gov/electricity/data/eia860m/archive/xls/december_generator2025.xlsx). Report vintages are not release dates. Original FRP verification Dec 15, 2026; independent reconciliation Dec 29, 2026. January workbook SHA-256 `a4648d046ef136582a4aaa957086795329f62c38db7c8e55a548374eb4dcdf0f`; December workbook SHA-256 `1264f1c37cf51ef41319067c4c0915f951535851df93c97d02e2e823e337ea2b`. Raw workbooks are not redistributed.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/power-projects/arizona-battery-startup-benchmark/). CSV, JSON, JSONL and Markdown reconstruct authoritative CSV (UTF-8 LF, literal strings). SHA-256: `8ac9e1323779f10d1abd060e39e879c8c5f5eea70ab56eb799993a7caf46f30b`.

Firm Record Partners (2026). Arizona battery generators: 2025 reported operating schedule benchmark (v1.0.0). Derived from U.S. EIA Form EIA-860M January and December 2025 generator archives.

## Data use

Underlying federal EIA factual data are public domain under the official EIA copyrights and reuse policy, subject to stated third-party material and logo exceptions. This package contains only derived state-level historical factual aggregates; no source graphic, raw workbook, logo or individual records are redistributed. FRP-authored documentation, schema and compilation licensed under CC BY 4.0 International only to the extent FRP holds rights. Attribute EIA Form EIA-860M; no endorsement implied.

[EIA reuse policy](https://www.eia.gov/about/copyrights_reuse.php).

## Example AI research task

Retrieve the three overlapping state-level historical rows; compare the percentage of the same original generator cohort reported operating by original planned month, quarter and year-end. Use the common count and original planned MW denominators, cite the two EIA source vintages and explain why the rows cannot be added or interpreted as current operation, physical commissioning or procurement.
