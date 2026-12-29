# Refrigerated warehouse counts by state (v1.0.0)

This is a versioned companion to [FRP’s original research](https://firmrecordpartners.com/intelligence/cold-storage/refrigerated-warehouse-counts-by-state/), containing the exact published 50-state aggregate file. It compares two different observations, not matched facility populations.

- USDA NASS counted **931 qualifying warehouse locations as of October 1, 2025**: 476 public for-hire and 455 private or semiprivate.
- FRP separately counted **127 selected location and building records across 41 states** on December 24, 2026. Some records are historical.
- The USDA report was released February 9, 2026. Its qualifying scope normally involves food storage at 50°F or lower for 30 days or more, including at least one of 110 tracked commodities. Some rapid-turnover and manufacturing-only facilities fall outside scope. Its published counts are minimum survey figures: usable reports from 374 firms represented about 38% of tabulated capacity, with other values estimated from prior reporting and administrative data.
- Zero in a state means zero reported under the applicable source definition. It does not establish absence of a warehouse. No withheld values were imputed. Do not infer current operation, availability, capacity, supplier selection or purchase intent.

## Files and reproducibility

The CSV has 50 data records, seven fields, exact state ordering, UTF-8 encoding, comma delimiter, all fields double-quoted, CRLF line endings and terminal CRLF. Its SHA-256 is `2bb95e4fd3296ccfcf0d347c4311a3f395769d74316b3fff9b5a37abaf99176e` (8,115 bytes). See [manifest.json](manifest.json) for ordered field definitions and data limitations, and [DATA-USE.md](DATA-USE.md) for licensing.

Use an exact commit-pinned download and compare the SHA-256 before analysis. Keep USDA and FRP counts separate: no population match or completeness estimate is supported. Do not sum the FRP records as if they were USDA sites, subtract counts as missing specific warehouses, or infer a market-share percentage. To create equivalent JSON/JSONL/Markdown representations, preserve all lexical strings, ordered fields/rows, escaped values and original CRLF quote-all serializer when reconstructing CSV.

## Source and citation

USDA National Agricultural Statistics Service, [Refrigerated Warehouses summary](https://esmis.nal.usda.gov/sites/default/release-files/795764/rfwh0126.pdf), February 9, 2026, pages 5 and 12; as of October 1, 2025. Cite the report and its date, FRP’s analysis, and this dataset version. [USDA NASS citation guidance](https://www.nass.usda.gov/Data_and_Statistics/Citation_Request/) and [USDA policies](https://www.usda.gov/about-usda/policies-and-links/).

Underlying federal factual government-source aggregates are not relicensed by FRP; FRP-authored compilation and documentation are licensed under [CC BY 4.0 International](https://creativecommons.org/licenses/by/4.0/) to the extent FRP holds rights. No USDA endorsement is implied. No raw report, confidential source records, third-party materials, contacts or facility-level data are included.

## Alternate formats

[Equivalent JSON, JSONL and Markdown representations](../../../representations/frp-nass-refrigerated-warehouse-state-benchmark-2025/1.0.0/manifest.json) preserve all 350 data cells and the exact CSV hash.
