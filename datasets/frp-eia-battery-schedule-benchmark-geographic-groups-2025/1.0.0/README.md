# How often battery generators met reported 2025 operating schedules: California and Texas versus other states

Firm Record Partners · version 1.0.0

The January 2025 EIA report listed 221 battery generator records originally scheduled for 2025, totaling 19,604.0 MW of original planned nameplate. In the December report, 53 were reported operating by their original planned month, 78 by the original planned quarter and 128 by year-end. California and Texas combined accounted for 125 initial records and 12,416.7 MW of original nameplate; 67 were reported operating by year-end. The other 23 states accounted for 96 records and 7,187.3 MW; 61 were reported operating by year-end. This is a historical comparison of record-based schedule realization, not a measure of current operation, actual delivered capacity, supplier demand or market concentration.

9 records × 12 fields.

## Method and limits

Select January 2025 Planned worksheet, exact broad Technology Batteries and planned operation year 2025. Match compound Plant ID + Generator ID across the four December base sections Operating, Planned, Retired and Canceled or Postponed, excluding Puerto Rico-specific (_PR) sheets consistent with prior benchmark. All 221 matched exactly once; 128 were reported operating by year-end, 83 in Planned and 10 in combined Canceled or Postponed at the national level. Compare December reported operating month to original planned month and quarter end; count only December Operating records. Sum original January planned nameplate for each qualifying nested threshold. Compare California and Texas combined with all other 23 states in the initial cohort, covering all 25 observed states; this grouping preserves full coverage without publishing individual smaller state timing/capacity cells. All disjoint timing intervals in the two geography groups contain at least 11 records. Grouping is an FRP disclosure and comparison choice, not EIA suppression. The two geographic groups are disjoint; national total overlaps both, and nested threshold rows overlap within each group. Never add nested counts or add national to group rows.

Generator records are not unique sites, facilities, projects, buyers or contracts. Historical broad geography only; no identifiers, exact locations, current operational status, infrastructure vulnerabilities, current/future dispatch, equipment detail beyond battery class, current supplier relationships or purchasing intent. Reported operating month is not independently verified physical commissioning or contractual deadline. Planned nameplate is not delivered capacity. Canceled or Postponed includes postponed cases, not proof of permanent cancellation. Do not add overlapping original EIA benchmark state/technology margins or Arizona subset to these rows. The existing FRP year-end article is related research, not a claim it contains this new comparison.

## Field definitions

- `geography_group`: National cohort or two disjoint grouped geographies: California and Texas combined, all other 23 observed states.
- `cohort_states_in_group`: Count of states with cohort records in geography, not total U.S. jurisdictions.
- `schedule_threshold`: Inclusive nested operating-month threshold relative to initial planned month (original month, quarter end or year end).
- `january_planned_generator_count`: Distinct January Planned battery generator records originally planned for 2025.
- `january_original_planned_nameplate_mw`: Original January planned full cohort nameplate MW.
- `meeting_threshold_generator_count`: Count of initial records reported Operating by threshold from December reported date.
- `meeting_threshold_original_planned_mw`: Original January nameplate MW for records reported Operating by threshold, not December operating MW.
- `january_report_vintage`: January 2025 Form EIA-860M report vintage, not actual release date.
- `december_report_vintage`: December 2025 Form EIA-860M report vintage, not actual release date.
- `aggregate_verification_date`: Date new FRP grouped aggregate verified.
- `january_report_url`: Official January source workbook URL.
- `december_report_url`: Official December source workbook URL.

## Original sources

[EIA data](https://www.eia.gov/electricity/data/eia860m/) · [January workbook](https://www.eia.gov/electricity/data/eia860m/archive/xls/january_generator2025.xlsx) 12570814 bytes SHA-256 `a4648d046ef136582a4aaa957086795329f62c38db7c8e55a548374eb4dcdf0f` · [December workbook](https://www.eia.gov/electricity/data/eia860m/archive/xls/december_generator2025.xlsx) 13463993 bytes SHA-256 `1264f1c37cf51ef41319067c4c0915f951535851df93c97d02e2e823e337ea2b`. Original FRP grouped aggregate verification December 29, 2026; source raw records not redistributed.

## Retrieve and cite

[FRP related research](https://firmrecordpartners.com/intelligence/power-projects/year-end-schedule-benchmark/). CSV, JSON, JSONL and Markdown exact lexical reconstruction, CSV SHA-256 `f0ee76b21d1c95052ab92ed97da9d2c999e224c0c5cae61c48bba976b8cfbd3e`.

Firm Record Partners (2026). How often battery generators met reported 2025 operating schedules: California and Texas versus other states (v1.0.0). EIA Form EIA-860M January/December 2025 generator archive comparison, verified December 29, 2026.

## Data use

Underlying federal EIA factual data public domain under official reuse policy subject to third-party/logo exceptions. Exact two previously verified official archive vintages. Only broad historical aggregate, no raw workbooks, record identities, logos or source charts redistributed. FRP authored compilation, schema and documentation only CC BY 4.0 International to extent FRP holds rights. Attribute EIA Form EIA-860M; no endorsement.

[EIA rights](https://www.eia.gov/about/copyrights_reuse.php).

## Example AI research task

Compare the fraction of the same initial battery cohort reported operating by original month, quarter and year-end for California and Texas combined versus the other 23 states. Use the common group count and original planned nameplate denominators, cite both report vintages and explain how nested thresholds and national totals overlap. Do not infer facility-level, current capacity, physical start-up, contract or equipment purchases.
