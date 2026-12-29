# USDA school equipment funding cumulative totals by jurisdiction, FY2009–2026

Firm Record Partners · version 1.0.0

One cumulative row for each of the 54 source jurisdictions, with historical funding totals and explicit missing round IDs. This comparison does not identify school-level recipients or refrigeration purchases.

54 records × 12 fields.

## Coverage and method

One jurisdiction row summarizing the 16 historic funding columns; sum exact listed amounts excluding blank cells and compare to source-reported row total. Missing round IDs preserve all 42 exact missing positions without reproducing the full state-by-round amount matrix. Empty missing_round_ids means no source blank; no source missing allocation is represented as zero.

Read exact numeric OOXML cell values as Decimal; sum before rounding to cents, ROUND_HALF_UP; source minus calculated sign. Cached public source totals separately retained, not forced to agree. Totals in cents rounded once; summing displayed rows may produce a cent-level difference. Do not add round and jurisdiction tables together, same source universe.

The source-reported grand total is $500,433,798.65; our sum of all listed nonblank jurisdiction-round cells is $500,433,797.68, preserving the $0.97 difference. FY2021 source minus sum is −$0.03 and FY2022 second round +$1.00; all other displayed round differences are $0.00. There are 822 positive cells, 42 blanks and no literal zeros. FY2013 has 38 blanks; FY2026 has four. The companion table covers the same source population and must not be added to this one.

Historical funding amounts listed by USDA, not expenditures, school-level awards, refrigeration-only spending, payments, individual purchases, supplier revenue or current procurement opportunities. The 54 workbook jurisdictions include states and other listed jurisdictions; no unlisted fiscal year is inferred or filled. FY2009 ARRA and FY2022 two distinct columns are preserved. The page was updated August 24, 2026; this is the source-page date, not a grant-award date. No automatic update commitment.

## Field definitions

- `jurisdiction`: Exact USDA jurisdiction label, including territories and DC as listed; not individual school names.
- `funding_rounds_in_workbook`: 16 observed source columns across 15 fiscal-year labels; no other years implied.
- `positive_amount_rounds`: Number of positive listed jurisdiction round amounts.
- `blank_amount_rounds`: Number of blank source rounds; not zero.
- `literal_zero_rounds`: Number of explicitly zero source amounts; zero throughout.
- `missing_round_ids`: Semicolon-delimited stable IDs of exact source blank cells, empty string means no missing round. Preserves missingness without releasing the entire state-round allocation matrix.
- `source_reported_jurisdiction_total_usd`: USDA row total (column R), rounded once to cents.
- `recalculated_round_sum_usd`: Sum of exact nonblank round amounts for jurisdiction, then rounded once to cents.
- `source_minus_sum_usd`: Source-reported total minus recalculated sum of nonblank exact allocation values, rounded to cents after subtraction. Negative means recalculated greater; zero may include subcent computational precision.
- `source_page_updated_date`: USDA program page last updated date (ISO), not a specific award or payment date.
- `verified_date`: FRP independent recalculation date (ISO), not a transaction date.
- `source_url`: Official original public USDA workbook URL.

## Original source and verification

[USDA grant-program historical workbook](https://www.fna.usda.gov/nslp/equipment-assistance-grants); [official workbook](https://www.fna.usda.gov/sites/default/files/resource-files/nslp-equipmentAssistanceGrants2026.xlsx) was freshly obtained from the agency and independently matched 31,043 bytes, SHA-256 `43b68d844661552f4452e6999c41a77dab50aae8124acd02765b1554208e73c7`. Independent December 29 Decimal recomputation verified exact source totals and blank counts. The workbook itself is not redistributed. Exact unrounded grand totals and reconciliation are in the machine-readable manifest.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/grocery-refrigeration/usda-school-equipment-funding-history/). CSV, JSON, JSONL and Markdown reconstruct the same authoritative data bytes. SHA-256 `1ae1dc6a33900f1bce8ee0958f0706ee62000cadd1fee222ab98dc81a10d517b`. JSON/JSONL use lexical strings; for numerical analysis parse monetary values as decimals, not binary floating point.

Firm Record Partners (2026). USDA school equipment funding cumulative totals by jurisdiction, FY2009–2026 (v1.0.0). Derived from USDA historical school equipment state awards workbook, page updated August 24, 2026.

## Data use

Underlying U.S. federal government funding-allocation facts are public domain. USDA official digital rights policy permits reuse of public-domain information with attribution and identifies exceptions; the relevant state-awards table is agency fiscal data and has no third-party restriction identified. FRP-authored analysis, documentation and schema are licensed CC BY 4.0 International only to the extent FRP holds rights. No raw workbook, source branding, individual school, recipient, dealer, personal record, restricted content, customer-specific or proprietary purchasing enrichment is distributed. No USDA endorsement.

[USDA digital rights and copyright policy](https://www.usda.gov/about-usda/policies-and-links).

## Use with an AI assistant

Retrieve this table and the manifest, identify the relevant historical funding patterns, preserve positive vs missing cells, and distinguish funding announcements from procurement and actual expenditures. Cite the source date and FRP version. To identify any supplier opportunity, separately verify school awards, specifications, quote status and actual purchase decisions.
