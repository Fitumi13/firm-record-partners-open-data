# U.S. refrigerated warehouse capacity: USDA state and national survey benchmarks, 2017–2025 (v1.0.0)

This dataset is a versioned companion to [FRP's original cold-storage capacity research](https://firmrecordpartners.com/intelligence/cold-storage/us-warehouse-capacity/). It provides five official USDA NASS biennial state and national survey snapshots with reported warehouse counts and gross/usable total, cooler and freezer volumes.

The **255 rows and 24 fields** cover the 50 states and a separate national aggregate for each October 1 snapshot in 2017, 2019, 2021, 2023 and 2025. This is an aggregate survey, not a list of facilities or commercial purchasing signals.

## Sources and methodology

| Observation | Report released | Approx. usable firm reports | Approx. share of tabulated capacity | Original report |
|---|---|---:|---:|---|
| 2017-10-01 | 2018-01-24 | 745 | 78% | [USDA NASS](https://esmis.nal.usda.gov/sites/default/release-files/x059c7329/tb09j8472/4f16c569t/CapaRefrWa-01-24-2018.pdf) |
| 2019-10-01 | 2020-01-27 | 690 | 72% | [USDA NASS](https://esmis.nal.usda.gov/sites/default/release-files/x059c7329/zg64v297x/z029pm98z/rfwh0120.txt) |
| 2021-10-01 | 2022-01-31 | 650 | 68% | [USDA NASS](https://esmis.nal.usda.gov/sites/default/release-files/x059c7329/kd17dw989/xd07hw40n/rfwh0122.txt) |
| 2023-10-01 | 2024-01-31 | 550 | 58% | [USDA NASS](https://esmis.nal.usda.gov/sites/default/release-files/x059c7329/cc08k3098/8p58r0665/rfwh0125.txt) |
| 2025-10-01 | 2026-02-09 | 374 | 38% | [USDA NASS](https://esmis.nal.usda.gov/sites/default/release-files/795764/rfwh0126.txt) |

Each report's count table and three capacity tables (pages 5, 7–9) supply the data; survey methodology is on page 12. The 2017 survey explains a change in program eligibility; do not join it to earlier survey vintages without separate scope review. Qualifying refrigerated warehouses store at least one of 110 tracked food commodities, normally for at least 30 days at 50°F or cooler. Public warehouses are for hire; private/semiprivate are a separate category. The source counts locations, not distinct management companies. Capacity is in **thousand cubic feet**. Gross vs usable capacity have different definitions; frozen juice tank storage is included. Source totals may not equal rounded components.

## How to interpret the data

- Blank means source (D), withheld to avoid identifying individual operations. The 2,255 blanks must never be imputed or reconstructed. The 582 source dash values mean genuine reported zero and are encoded as 0.
- The approximate response capacity shares above are not response rates by number of firms. Nonresponse estimates use prior reports or administrative data; the source describes published values as minimum figures, not a complete census. Declining reported coverage is material when evaluating changes.
- Keep the United States aggregate separate from state rows. Do not infer precise current capacity, availability, supplier relationships, facility openings or purchases.
- This is the longer version of the published series; the overlapping 2019–2025 export is not a separate release.

## Files, reproducibility and citation

[us-cold-storage-capacity-2017-2025.csv](us-cold-storage-capacity-2017-2025.csv) is the authoritative CSV (46,867 bytes; SHA-256 `21cfc3c1e3769d7511cb8efdc0bfb747211f12cc121c202dbe09083ee8f68539`). Read the [manifest](manifest.json) for source, field descriptions, limits and version metadata; see [licensing](DATA-USE.md). Reproduce using UTF-8, comma delimiter, minimal quotes, LF line endings and terminal LF; preserve all 24-field row values in the original order.

Use exact commit-pinned copies and verify the authoritative checksum before analysis. An AI assistant can compare reported capacity by state and date, respecting gross/usable and cooler/freezer definitions. Preserve source links, survey/report dates and disclosures; do not fill withheld cells or infer individual commercial opportunities.

Firm Record Partners, U.S. refrigerated warehouse capacity: USDA state and national survey benchmarks, 2017–2025, dataset v1.0.0. Derived from USDA National Agricultural Statistics Service, Capacity of Refrigerated Warehouses, 2017, 2019, 2021, 2023 and 2025 summaries. [FRP research](https://firmrecordpartners.com/intelligence/cold-storage/us-warehouse-capacity/). Cite the original reports, this version and FRP's analysis. Underlying USDA federal facts remain public domain as applicable. FRP-authored compilation and documentation CC BY 4.0 International only to the extent rights exist. No USDA endorsement. See [USDA rights policy](https://www.usda.gov/about-usda/policies-and-links).

[Equivalent JSON, JSONL and Markdown representations](../../../representations/frp-nass-us-cold-storage-capacity-2017-2025/1.0.0/manifest.json) preserve all 6,120 data cells and the authoritative CSV checksum.
