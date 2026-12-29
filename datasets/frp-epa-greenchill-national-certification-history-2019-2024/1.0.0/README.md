# EPA GreenChill certification records and tier mix, 2019–2024

Firm Record Partners · version 1.0.0

EPA published GreenChill source files contain 584 certification rows in the 2019 workbook and 956 in the July 19, 2024 map snapshot, with Platinum rows rising from 341 (58.39%) to 798 (83.47%). The 2022 and 2023 workbooks independently published separate files but show identical aggregate counts in the prior verified extract. These are voluntary certification records across six distinct source vintages, not a measure of installed equipment, unique stores, national market share, annual certification issuances, current operations or purchases.

6 records × 12 fields.

## Coverage and method

Select all rows beneath the single header in each of the official 2019–2021 GreenChill historical workbooks. Count only the State and Certification Level columns, normalize two-letter jurisdiction labels with trim and uppercase, and count literal Platinum, Gold and Silver. All 584, 662 and 809 rows reconcile with no missing jurisdiction or tier. For 2022–2024 use the exact prior FRP aggregate 136-row v1.0.0 CSV (SHA-256 e944f272548e0262fd96b96806bd66a0ab14034931e367e00cda05f9d668e91b), keeping national totals separate from state rows and independently re-summing the latter. One row per EPA snapshot year. Compute Platinum share as Platinum count divided by total count × 100, Decimal rounding to two decimal places. Non-Platinum is Gold plus Silver; no additional data inferred. The current EPA web page confirms July 19, 2024 data, not a 2026 snapshot. Its December 4, 2026 page update and workbook HTTP Last-Modified dates are not source as-of dates.

The sources are historical snapshots or workbooks labelled by year, not necessarily an annual issuance series or complete census. Date blank for 2019–2023 because exact as-of dates were not established; 2024 is July 19, 2024. The 2022 and 2023 separately named files have identical aggregate counts, not necessarily identical stores. No same-store panel, equipment specifications, identities, facility locations, current operations, certification retention/expiry, actual retrofit or purchase inferred. National counts do not measure market share. No inter-year totals added; counts may include certifications for a store over multiple vintages. Prior 2022–2024 table and new companion overlap; do not add them.

## Field definitions

- `snapshot_year`: Published source year label, not issuance/renewal date.
- `known_as_of`: Exact as-of date only where established; empty means unknown.
- `source_kind`: Historical EPA workbook or published EPA map snapshot.
- `reported_jurisdictions`: Number of two-letter state/DC labels represented in source (not full national universe).
- `platinum_rows`: Count of source-public Platinum certification rows.
- `gold_rows`: Count of source-public Gold certification rows.
- `silver_rows`: Count of source-public Silver certification rows.
- `total_rows`: Sum of Platinum, Gold and Silver source rows.
- `platinum_share_pct`: Platinum share of this snapshot’s rows, percent, rounded to two decimals.
- `non_platinum_rows`: Gold plus Silver rows, not distinct stores or inferred low-GWP equipment.
- `verified_date`: FRP aggregate verification date.
- `source_url`: Original official source URL, prior 2022–24 source links unchanged.

## Original sources

[EPA current source](https://www.epa.gov/greenchill/greenchill-certified-stores) · [historical workbooks](https://www.epa.gov/greenchill/greenchill-certified-stores-historical-data). The exact three newly downloaded workbook hashes are listed in the manifest; the earlier 2022–24 figures were separately re-summed from the prior verified source-linked FRP aggregate, not newly downloaded source data. Raw source records not redistributed.

## Retrieve and cite

[FRP related state/tier analysis](https://firmrecordpartners.com/intelligence/grocery-refrigeration/greenchill-certified-stores-by-state/), not a claim that it publishes these new earlier years. CSV, JSON, JSONL and Markdown reconstruct exact authoritative CSV SHA-256 `a9eda511c56acd4dd15969779daeed54548d1ec3df5b2765ead7279db331354a`. Blank dates stay blank.

Firm Record Partners (2026). EPA GreenChill certification records and tier mix, 2019–2024 (v1.0.0). Historical EPA GreenChill workbooks and July 19, 2024 map snapshot (national counts), source verification December 29, 2026.

## Data use

Only derived national counts and shares of government-published certification records, with attribution. EPA disclaimers note commercial reproduction of individual documents may be restricted; no source workbook, underlying individual/store rows, graphics, addresses, coordinates, brand details, third-party material, personal or proprietary enrichment is redistributed. Underlying government factual aggregates retain public-domain status where applicable; FRP-authored analysis, schema, compilation and documentation only CC BY 4.0 to the extent FRP holds rights. No EPA endorsement.

[EPA disclaimers](https://www.epa.gov/web-policies-and-procedures/epa-disclaimers).

## Use with an AI assistant

Compare the 2019–2024 published national GreenChill record counts and Platinum shares. Preserve blanks and dates, cite the sources, and explain why these snapshots cannot establish individual store transitions, current refrigeration demand or equipment purchases.
