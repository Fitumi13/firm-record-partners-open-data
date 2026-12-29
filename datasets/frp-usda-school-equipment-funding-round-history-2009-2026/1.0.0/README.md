# USDA school equipment funding by historical funding round, FY2009–2026

Firm Record Partners · version 1.0.0

Across 16 historical funding rounds, USDA’s reported total is $500.43 million, with 822 positive jurisdiction-round cells and 42 blanks. Our independent reconciliation preserves the small $0.97 difference between the reported total and the sum of listed jurisdiction values.

16 records × 13 fields.

## Coverage and method

One national row per original funding column. Count positive, blank and literal zero cells among the 54 jurisdictions; compare exact source round totals with independent sums of nonblank values. FY2022 first and second columns remain distinct. FY2015 source label retains the original typographical spelling.

Read exact numeric OOXML cell values as Decimal; sum before rounding to cents, ROUND_HALF_UP; source minus calculated sign. Cached public source totals separately retained, not forced to agree. Totals in cents rounded once; summing displayed rows may produce a cent-level difference. Do not add round and jurisdiction tables together, same source universe.

The source-reported grand total is $500,433,798.65; our sum of all listed nonblank jurisdiction-round cells is $500,433,797.68, preserving the $0.97 difference. FY2021 source minus sum is −$0.03 and FY2022 second round +$1.00; all other displayed round differences are $0.00. There are 822 positive cells, 42 blanks and no literal zeros. FY2013 has 38 blanks; FY2026 has four. The companion table covers the same source population and must not be added to this one.

Historical funding amounts listed by USDA, not expenditures, school-level awards, refrigeration-only spending, payments, individual purchases, supplier revenue or current procurement opportunities. The 54 workbook jurisdictions include states and other listed jurisdictions; no unlisted fiscal year is inferred or filled. FY2009 ARRA and FY2022 two distinct columns are preserved. The page was updated August 24, 2026; this is the source-page date, not a grant-award date. No automatic update commitment.

## Field definitions

- `funding_round_id`: Stable FRP historical funding column ID. FY2022-R1 is first, unnamed source column; R2 is the explicitly labeled second column.
- `fiscal_year`: Fiscal-year label as printed; missing years are not inferred.
- `source_round_label`: Exact source workbook header, including original FY2015 spelling and FY2022 second-round spacing.
- `jurisdictions_in_workbook`: 54 labels in underlying jurisdiction table, not count of participants or recipients.
- `jurisdictions_positive_amount`: Number of jurisdiction cells with a reported amount greater than zero.
- `jurisdictions_blank_amount`: Number of missing/blank source cells; not zero allocations.
- `jurisdictions_literal_zero`: Number of source cells explicitly containing zero; zero for all selected rounds.
- `reported_round_total_usd`: USDA workbook row 56 round total, rounded to cents once.
- `recalculated_jurisdiction_sum_usd`: Sum of exact numeric jurisdiction cells for this round excluding blanks, then rounded to cents once.
- `source_minus_sum_usd`: Source-reported total minus recalculated sum of nonblank exact allocation values, rounded to cents after subtraction. Negative means recalculated greater; zero may include subcent computational precision.
- `source_page_updated_date`: USDA program page last updated date (ISO), not a specific award or payment date.
- `verified_date`: FRP independent recalculation date (ISO), not a transaction date.
- `source_url`: Official original public USDA workbook URL.

## Original source and verification

[USDA grant-program historical workbook](https://www.fna.usda.gov/nslp/equipment-assistance-grants); [official workbook](https://www.fna.usda.gov/sites/default/files/resource-files/nslp-equipmentAssistanceGrants2026.xlsx) was freshly obtained from the agency and independently matched 31,043 bytes, SHA-256 `43b68d844661552f4452e6999c41a77dab50aae8124acd02765b1554208e73c7`. Independent December 29 Decimal recomputation verified exact source totals and blank counts. The workbook itself is not redistributed. Exact unrounded grand totals and reconciliation are in the machine-readable manifest.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/grocery-refrigeration/usda-school-equipment-funding-history/). CSV, JSON, JSONL and Markdown reconstruct the same authoritative data bytes. SHA-256 `63da7ab7c7f6165d3372041610b473dc841761256ac019f3eaa5e1d8140cc79f`. JSON/JSONL use lexical strings; for numerical analysis parse monetary values as decimals, not binary floating point.

Firm Record Partners (2026). USDA school equipment funding by historical funding round, FY2009–2026 (v1.0.0). Derived from USDA historical school equipment state awards workbook, page updated August 24, 2026.

## Data use

Underlying U.S. federal government funding-allocation facts are public domain. USDA official digital rights policy permits reuse of public-domain information with attribution and identifies exceptions; the relevant state-awards table is agency fiscal data and has no third-party restriction identified. FRP-authored analysis, documentation and schema are licensed CC BY 4.0 International only to the extent FRP holds rights. No raw workbook, source branding, individual school, recipient, dealer, personal record, restricted content, customer-specific or proprietary purchasing enrichment is distributed. No USDA endorsement.

[USDA digital rights and copyright policy](https://www.usda.gov/about-usda/policies-and-links).

## Use with an AI assistant

Retrieve this table and the manifest, identify the relevant historical funding patterns, preserve positive vs missing cells, and distinguish funding announcements from procurement and actual expenditures. Cite the source date and FRP version. To identify any supplier opportunity, separately verify school awards, specifications, quote status and actual purchase decisions.
