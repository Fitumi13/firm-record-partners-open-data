# EPA GreenChill published certification records by state and tier, 2022–2024 (v1.0.0)

This versioned companion to [FRP's original GreenChill research](https://firmrecordpartners.com/intelligence/grocery-refrigeration/greenchill-certified-stores-by-state/) contains counts of reported certification rows, not a census of grocery stores.

| Snapshot label | Published certification rows | Platinum | Gold | Silver | Reported jurisdictions |
|---|---:|---:|---:|---:|---:|
| 2022 | 893 | 610 | 114 | 169 | 44 |
| 2023 | 893 | 610 | 114 | 169 | 44 |
| 2024 (as of July 19) | 956 | 798 | 74 | 84 | 45 |

## Scope and interpretation

The official [EPA historical data](https://www.epa.gov/greenchill/greenchill-certified-stores-historical-data) labels the 2022 and 2023 workbooks separately. Their binary checksums are different, but **the state/tier aggregate counts are identical**. We cannot identify individual store continuity or absence of change from this aggregate result. Exact as-of dates for the earlier workbooks are not established, so the source-date cells remain empty. EPA's [current certified stores page](https://www.epa.gov/greenchill/greenchill-certified-stores) dates the 2024 snapshot to July 19, 2024; it is not current operational verification.

Each snapshot reports a subset of jurisdictions with certification records (2024 includes 44 states and DC). Zero means no source record for that tier in a listed jurisdiction; a jurisdiction missing from the file is not a zero row. National/all-reported-jurisdictions totals duplicate the corresponding component count rows. Do not add both levels together. Certification is voluntary, so these data cannot establish market completeness, individual operating status, equipment specifications, capacity or procurement. Do not use small counts to identify stores.

## Files, reproducibility and citation

The [authoritative CSV](greenchill-published-snapshots.csv) has 136 rows, eight fields and 20,657 bytes; SHA-256 `e944f272548e0262fd96b96806bd66a0ab14034931e367e00cda05f9d668e91b`. See [manifest.json](manifest.json) for the exact source receipts, dates, field dictionary and limitations. Preserve UTF-8, comma delimiter, minimal quoting, LF line endings and terminal LF. Verify the checksum of a version-pinned download.

An AI assistant can compare reported state/tier counts across the three snapshots, retaining dates, source provenance, unknown-date blanks and the national/state distinction. It must not infer facility continuity, current operating status or purchasing opportunities.

Firm Record Partners, EPA GreenChill published certification records by state and tier, 2022–2024, dataset v1.0.0. Derived from U.S. Environmental Protection Agency GreenChill program, historical 2022 and 2023 certified-store workbooks and July 19, 2024 published map snapshot. [Source licensing](https://www.epa.gov/web-policies-and-procedures/epa-disclaimers) and [specific EPA GreenChill public data item](https://epa.maps.arcgis.com/sharing/rest/content/items/22f26d5aa95e4384b6cbd636aa964bbc?f=json). Underlying government factual aggregates retain applicable public-domain status; FRP-authored compilation/documentation CC BY 4.0 only to the extent FRP holds rights. No EPA endorsement. No raw worksheets, map, feature geometry, store-level identities, addresses, brands or contact records are included. See [DATA-USE.md](DATA-USE.md).

[Equivalent format manifest](../../../representations/frp-epa-greenchill-published-certification-snapshots-2022-2024/1.0.0/manifest.json) documents JSON, JSONL and Markdown copies preserving all 1,088 cells and the exact CSV checksum.
