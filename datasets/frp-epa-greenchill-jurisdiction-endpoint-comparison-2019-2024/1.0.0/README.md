# EPA GreenChill certification records by jurisdiction: 2019 and 2024 comparison

Firm Record Partners · version 1.0.0

Among 40 jurisdictions appearing in both EPA GreenChill published snapshots, Michigan had the largest increase in certification record count (+41), followed by Pennsylvania (+38) and Illinois (+29). North Carolina had the largest decrease (−8). Two jurisdictions appeared only in the 2019 workbook, and five only in the July 19, 2024 map snapshot. The 47-row comparison records the union of represented jurisdictions. An absent jurisdiction is blank, not zero; counts are historical voluntary certification records, not a census of facilities, installations or equipment demand.

47 records × 11 fields.

## Coverage and method

Count only the two-letter jurisdiction and literal certification tier fields in the EPA 2019 historical workbook. Reconcile 584 rows including 341 Platinum across 42 represented jurisdictions. Compare with the exact prior verified 136-row FRP state/tier aggregate (SHA-256 e944f272548e0262fd96b96806bd66a0ab14034931e367e00cda05f9d668e91b) selecting its 45 July 19, 2024 jurisdiction rows, excluding the separate national total, and independently re-summing 956 rows including 798 Platinum. Union jurisdictions; compare counts only for the 40 represented in both. Platinum share is Platinum rows / all tier rows × 100, rounded to two decimals. Change in share uses unrounded shares, rounded to two decimal percentage points. No imputation for absent jurisdictions. The exact 2019 as-of date is not established.

The endpoint snapshots cover voluntary certification records, not a stable panel of stores or market share. Counts may represent a store in multiple vintages. The 2019 source has only a year label; current EPA web page reports July 19, 2024 map data, not 2026. A change in record count is not a measure of openings, closures, transitions, purchase, installed capacity or current operation. Jurisdictions not present in an endpoint are blank; do not infer zero or calculate changes. No per-store data or individual identifiers included. This comparative dataset overlaps with the national historical and 2022–2024 state/tier datasets; do not add these records together.

## Field definitions

- `jurisdiction`: Reported two-letter jurisdiction label.
- `presence_in_published_snapshots`: Whether the jurisdiction is represented in both, 2019 only, or 2024 only; not evidence of zero.
- `2019_total_rows`: Count of 2019 source records; blank if jurisdiction absent.
- `2019_platinum_rows`: 2019 Platinum rows; blank if absent.
- `2019_platinum_share_pct`: 2019 Platinum share of all jurisdiction rows, percent, blank if absent.
- `2024_total_rows`: Count of July 19, 2024 source records; blank if absent.
- `2024_platinum_rows`: 2024 Platinum rows; blank if absent.
- `2024_platinum_share_pct`: 2024 Platinum share, percent, blank if absent.
- `total_rows_change_if_both`: 2024 minus 2019 total count only for jurisdictions present in both.
- `platinum_share_point_change_if_both`: 2024 minus 2019 Platinum share, percentage points, calculated from unrounded shares for both only.
- `verified_date`: FRP verification date.

## Original sources

[EPA current source](https://www.epa.gov/greenchill/greenchill-certified-stores) · [historical workbooks](https://www.epa.gov/greenchill/greenchill-certified-stores-historical-data). The exact 2019 workbook hash is listed in the manifest; 2024 figures were independently re-summed from the prior verified source-linked FRP aggregate, not newly downloaded source data. Raw source records not redistributed.

## Retrieve and cite

[FRP related state/tier analysis](https://firmrecordpartners.com/intelligence/grocery-refrigeration/greenchill-certified-stores-by-state/), not a claim that it publishes these new earlier years. CSV, JSON, JSONL and Markdown reconstruct exact authoritative CSV SHA-256 `91913c1e0de702c54a16ff3dc7878e54d21f929af1ce9380b3c4e1e3addf2bdf`. Blank endpoint measurements and comparison fields stay blank; they are not zero.

Firm Record Partners (2026). EPA GreenChill certification records by jurisdiction: 2019 and 2024 comparison (v1.0.0). Historical EPA GreenChill workbooks and July 19, 2024 map snapshot (jurisdiction endpoint comparison), source verification December 29, 2026.

## Data use

Only derived jurisdiction-level counts and shares from government-published certification facts are distributed with attribution. EPA disclaimers note commercial reproduction of individual documents may be restricted; no raw workbooks, individual/store rows, graphics, addresses, coordinates, brand details, third-party material, personal or proprietary enrichment is redistributed. Underlying government factual aggregates retain public-domain status where applicable; FRP-authored analysis, schema, compilation and documentation only CC BY 4.0 to the extent FRP holds rights. No EPA endorsement.

[EPA disclaimers](https://www.epa.gov/web-policies-and-procedures/epa-disclaimers).

## Use with an AI assistant

Rank the common jurisdictions by verified change in certification records or Platinum share. Preserve missing values and dates, cite the sources, and explain why differences cannot establish individual store transitions, current refrigeration demand or equipment purchases.
