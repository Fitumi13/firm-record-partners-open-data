# How often generators planned in January appeared in December’s Operating inventory, 2023–2025

Firm Record Partners · version 1.0.0

Of the fixed January cohorts, 371 of 712 (52.11%) in 2023, 469 of 795 (58.99%) in 2024, and 523 of 839 (62.34%) in 2025 appeared in the December Operating tab. This compares generator counts, not delivered power or completed projects.

191 rows × 13 fields.

## Coverage and method

Each annual cohort freezes distinct (EIA plant ID, generator ID) keys on the January Planned base worksheet with reported planned operation year equal to that calendar year. Dedicated Puerto Rico tabs are excluded. Use January geography and reported technology. Match exact keys against the four December base tabs (Operating, Planned, Canceled or Postponed, Retired). Multiple distinct qualifying statuses are Ambiguous; no match is Absent, not canceled. Canceled or Postponed is a combined source category; no separation inferred. Aggregate separately at year-wide, state and technology levels; these breakdowns overlap and must not be added together. Annual cohorts may overlap in identity; rows count generators, not plants, projects, total annual additions or calendar-month on-time rates. The preliminary and revisable form covers plants at least 1 MW combined nameplate. An inventory label is not independent verification of commissioning, availability, delivered power, procurement, equipment purchases or project success. Preserve missing technology as blank or technology:; never impute. A missing group is not numeric zero.

142 state, 46 technology and 3 national rows. Independently reconstructed both tables from all six official archived workbooks Dec29; 382 rows, 3,247 numeric cells, zero mismatches.

## Fields

- `cohort_year`: January calendar-year cohort.
- `group_type`: Grouping type: all, state or technology.
- `group`: Non-Puerto Rico national total, January state postal code, or January reported technology; one blank technology in 2024 is unknown, not zero.
- `january_cohort_units`: Distinct eligible January generator keys.
- `december_operating`: Count of cohort generator keys classified Operating in December.
- `december_planned`: Count of cohort generator keys classified Planned in December.
- `december_canceled_or_postponed`: Count of cohort generator keys classified Canceled or Postponed in December.
- `december_retired`: Count of cohort generator keys classified Retired in December.
- `december_ambiguous`: Count of cohort generator keys classified Ambiguous (multiple distinct qualifying statuses) in December.
- `december_absent`: Count of cohort generator keys classified Absent (no exact December match) in December.
- `december_operating_share_pct`: Percent of January generator count in December Operating (rounded to 2 decimals, original formatting retained).
- `eia_january_file`: Original EIA January archived workbook URL.
- `eia_december_file`: Original EIA December archived workbook URL.

## Source and verification

U.S. Energy Information Administration (EIA), Preliminary Monthly Electric Generator Inventory (Form EIA-860M); source: https://www.eia.gov/electricity/data/eia860m/. Independently rechecked December 29, 2026.

- [January 2023](https://www.eia.gov/electricity/data/eia860m/archive/xls/january_generator2023.xlsx): `52c173bfbef46d4850355e89a3f786cc4f749f9d2c9c01a73f74c31795ec5ec1` (9,417,676 bytes)
- [December 2023](https://www.eia.gov/electricity/data/eia860m/archive/xls/december_generator2023.xlsx): `cb23a95036f99ad6f43c756c5c7d050953337149a452291760240abf881ebf00` (10,097,123 bytes)
- [January 2024](https://www.eia.gov/electricity/data/eia860m/archive/xls/january_generator2024.xlsx): `d8fd6cd287dde8f0cafa4f511d4e2f92583a88ff912b5e03a569b5653958c6a7` (9,808,201 bytes)
- [December 2024](https://www.eia.gov/electricity/data/eia860m/archive/xls/december_generator2024.xlsx): `22c742b72fd7709d4632a92074fa968cc5a728b9c8f0cbc82959b327e0eba8e7` (12,520,937 bytes)
- [January 2025](https://www.eia.gov/electricity/data/eia860m/archive/xls/january_generator2025.xlsx): `a4648d046ef136582a4aaa957086795329f62c38db7c8e55a548374eb4dcdf0f` (12,570,814 bytes)
- [December 2025](https://www.eia.gov/electricity/data/eia860m/archive/xls/december_generator2025.xlsx): `1264f1c37cf51ef41319067c4c0915f951535851df93c97d02e2e823e337ea2b` (13,463,993 bytes)

## Interpretation and use

Compare the same grouping and measure across the three fixed yearly cohorts. Counts and January nameplate MW are complementary, not interchangeable; do not sum overlapping group types, infer generator identities or claim actual purchases. Companion dataset ID: `frp-eia-generator-year-end-cohort-nameplate-mw-2023-2025`.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/power-projects/year-end-schedule-benchmark/). CSV, JSON, JSONL and Markdown exactly reconstruct the canonical bytes. SHA-256: `de640d2e704c2a7ad97c133c48916ee8164974028220936d194d866466a9f7ba`. Field values in JSON/JSONL are lexical strings to preserve decimal formatting and missing values.

Firm Record Partners (2026). How often generators planned in January appeared in December’s Operating inventory, 2023–2025 (v1.0.0). Source: U.S. Energy Information Administration, Form EIA-860M January and December archives, 2023–2025; independently reconciled December 29, 2026.

## Reuse

Government factual aggregate only. EIA permits use and distribution of its government data with acknowledgment; third-party protected content and logos excluded. FRP-authored compilation and documentation licensed CC BY 4.0 only to the extent FRP holds rights. Underlying governmental facts remain nonexclusive/public domain. No EIA endorsement. No original plant or generator rows, IDs, names, coordinates, site configurations, private enrichments, or purchasing records are included.

[EIA reuse policy](https://www.eia.gov/about/copyrights_reuse.php).
