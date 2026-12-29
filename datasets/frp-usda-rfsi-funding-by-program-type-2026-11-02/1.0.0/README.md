# USDA RFSI funding and refrigeration text-screen prevalence by project type

Firm Record Partners · version 1.0.0

In the 1,463 unique listed projects in USDA’s November 2, 2026 workbook, 1,055 were reported as Equipment Only ($75,750,758.00 listed whole-project funding) and 408 as Infrastructure ($232,588,633.08). FRP’s earlier strict text screen from the exact same workbook identified 337 and 148 refrigeration-scope candidates, respectively (31.94% and 36.27% of each reported project type). These are text-screen prevalence rates, not established refrigeration purchasing rates.

2 records × 11 fields.

## Method and limitations

Read the official RFSI Public Dataset sheet; count unique nonblank Project ID by exact Project Type, sum decimal Total Funding Awarded values. Six blank/non-data rows excluded; no duplicate IDs or missing counted funding amounts. The prior independently verified, published FRP national text-screen row from the identical source workbook supplies candidate counts by project type; the text regex was not rerun for this companion. Subtract prior candidates from the all-project denominator and calculate candidate share rounded to two decimals. Not in the strict screen means no match to the prior screen, not proof of no refrigeration. Do not allocate candidate funding to equipment-only versus infrastructure without separate evidence.

Reported USDA workbook project type and listed whole-project awards, not grant agreements, actual disbursements, eligible refrigeration-only dollars, equipment orders, supplier revenue, uncommitted scope, specified quantities, installation or facility count. Text candidates are not independently confirmed purchasing opportunities and may include false positives/negatives. No recipient identities, names, narratives, product descriptions, personal information or raw spreadsheet redistributed. No new narrative or independent reclassification of the 485 prior candidates. Only frozen workbook vintage, not the current program universe.

## Field definitions

- `reported_project_type`: Exact reported source Project Type label.
- `all_project_count`: Count unique nonblank Project ID in project type.
- `listed_whole_project_funding_usd`: Sum of listed Total Funding Awarded for whole projects, USD, two decimals.
- `prior_strict_refrigeration_text_screen_count`: Candidate count from previously published corresponding program-type field of national row, not new screen.
- `not_in_prior_strict_screen_count`: All count less prior candidate count; not evidence of no refrigeration.
- `prior_strict_screen_share_pct`: Prior strict candidates divided by all projects in type ×100 rounded to two decimals.
- `source_workbook_modified_date`: Official workbook core metadata modified date, not release or award date.
- `source_retrieval_date`: Date exact source bytes retrieved for companion aggregation.
- `source_workbook_url`: Original official USDA workbook.
- `source_workbook_sha256`: Exact source workbook SHA-256.
- `prior_screen_csv_sha256`: Exact already-published related national-screen CSV checksum.

## Original sources

[USDA workbook](https://www.ams.usda.gov/sites/default/files/media/RFSISubAwardPublicDataset.xlsx), exact SHA-256 `22f69eea45a658528af199b4f429b4dff1a3fd07c918ab2b08ecdf8991086673`, 501749 bytes; [earlier published FRP text-screen national row](https://raw.githubusercontent.com/Fitumi13/firm-record-partners-open-data/33dde663717e2e4cf3fb5fb2031f119cefcc58af/datasets/frp-usda-rfsi-refrigeration-screen-2026-12-22/1.0.0/rfsi-refrigeration-screen-by-jurisdiction-2026-12-22.csv), SHA-256 `f3e0d7bc7ccd69e153608da1bf3cd8f6b8e44ffd870e47a6dda4165b10180b39`, 12710 bytes.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/grocery-refrigeration/usda-rfsi-refrigeration-investments/). Equivalent CSV, JSON, JSONL and Markdown (UTF-8 LF lexical strings), CSV SHA-256 `bda0ecd65546908e1434c69391abce8d53ffd4b9ed0563e70a6b68eaa5c65419`.

Firm Record Partners (2026). USDA RFSI funding and refrigeration text-screen prevalence by project type (v1.0.0). USDA RFSI workbook metadata modified November 2, 2026; companion calculation verified December 29, 2026.

## Data use

USDA federal factual aggregates are public domain; the exact same official workbook and facts-only source scope were previously rights-cleared and distributed in the public FRP RFSI aggregate. USDA policies linked below; no applicant-written text, third-party content, graphic, logos or raw workbook redistributed. FRP-authored compilation/schema/documentation only CC BY 4.0 International to extent FRP holds rights. No USDA endorsement.

[USDA rights](https://www.usda.gov/about-usda/policies-and-links).

## Example AI research task

Compare both project types, calculate the share of prior text candidates, and distinguish the listed funding total from actual spend or open equipment orders. Cite the exact workbook vintage and prior screen. Do not add overlapping aggregates or infer which suppliers will be selected.
