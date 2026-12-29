# Where USDA school equipment funding was concentrated across 14 complete historical rounds

Firm Record Partners · version 1.0.0

California, Texas, Florida, New York and Georgia formed the same top five in all 14 complete historical funding columns. Their combined share ranged from 34.46% to 43.63% (median 40.78%). This is concentration of listed federal funding allocations, not equipment purchases, spending, supplier revenue or proof of market share. Two incomplete rounds remain in the table but are not comparable.

16 records × 12 fields.

## Coverage and method

One row for each of the 16 official workbook funding columns. Compute amount ranking and top-five share only when all 54 listed jurisdiction amounts are numeric. The five jurisdiction names are ranked in descending amount. Preserve FY2013 and FY2026 rows and the exact 38 and four blanks, and use NOT_COMPARABLE in top-five fields instead of imputing missing amounts. Compare shares on the recalculated nonblank totals (all 54 in complete columns), not source-reported totals. No top-five cutoff ties or exact ties among the five in complete rounds. Median over 14 unrounded shares. The source population is identical to the national round history and cumulative jurisdiction totals; the additional statistic is the within-round concentration and rank order, not a duplicate national total.

Read exact numeric OOXML cell values as Decimal; sum before rounding to cents, ROUND_HALF_UP; source minus calculated sign. Compute percentages and median using unrounded exact Decimal values and round once to two decimal places. Rank jurisdictions by numeric amount, with alphabetical label only as deterministic tie-breaker (no top-five ties in complete rounds). The denominator is the recalculated sum of 54 numeric cells, not source-reported rounded total. The same underlying funding population appears in the companion datasets; do not add them.

The source-reported grand total is $500,433,798.65; our sum of all listed nonblank jurisdiction-round cells is $500,433,797.68, preserving the $0.97 difference. FY2021 source minus sum is −$0.03 and FY2022 second round +$1.00; all other displayed round differences are $0.00. There are 822 positive cells, 42 blanks and no literal zeros. FY2013 has 38 blanks; FY2026 has four. The two existing FRP cumulative-jurisdiction and national round tables cover the same source population. This companion adds concentration and top-five membership per complete round; do not add overlapping datasets.

Concentration is calculated only for the 14 funding columns with all 54 jurisdiction amounts reported. FY2013 and FY2026 contain 38 and four blanks, respectively; all concentration fields are explicitly NOT_COMPARABLE for these two rounds, not zero. The full population is the workbook’s 54 listed jurisdictions, not every school, district or possible jurisdiction. Historical funding amounts listed by USDA, not expenditures, school-level awards, refrigeration-only spending, payments, individual purchases, supplier revenue or current procurement opportunities. The 54 workbook jurisdictions include states and other listed jurisdictions; no unlisted fiscal year is inferred or filled. FY2009 ARRA and FY2022 two distinct columns are preserved. The page was updated August 24, 2026; this is the source-page date, not a grant-award date. No automatic update commitment.

## Field definitions

- `funding_round_id`: Distinct original historical funding column ID. FY2022-R1 and R2 are separate columns.
- `fiscal_year`: Fiscal-year label from source.
- `jurisdictions_expected`: 54 source jurisdiction labels, not all potential recipients.
- `jurisdictions_reported`: Positive numeric jurisdiction cells; no explicit zero cells occur.
- `jurisdictions_blank`: Missing source cells, not zero.
- `coverage_status`: COMPLETE means all 54 cells reported; INCOMPLETE means one or more blanks.
- `recalculated_listed_funding_usd`: Sum of exact nonblank source amounts, rounded once to cents; in incomplete rounds this is only the listed sum.
- `top_five_jurisdictions_rank_order`: Five jurisdiction labels ranked by amount (semicolon-separated) only for COMPLETE rows; NOT_COMPARABLE otherwise.
- `top_five_funding_usd`: Sum of top five exact amounts, rounded to cents; NOT_COMPARABLE for incomplete rows.
- `top_five_share_pct`: Top five exact sum divided by all 54 exact amounts times 100, rounded once to two decimals; NOT_COMPARABLE for incomplete rows.
- `verified_date`: FRP aggregate recalculation date, not award or transaction date.
- `source_url`: Exact official USDA original workbook URL.

## Original source and verification

[USDA grant-program historical workbook](https://www.fna.usda.gov/nslp/equipment-assistance-grants); [official workbook](https://www.fna.usda.gov/sites/default/files/resource-files/nslp-equipmentAssistanceGrants2026.xlsx) was previously retrieved directly from USDA and matched the preserved, authorized 31,043 byte source, SHA-256 `43b68d844661552f4452e6999c41a77dab50aae8124acd02765b1554208e73c7`. FRP Decimal calculation on the exact preserved bytes checked the source totals and blank counts; separate independent package validation is required. The workbook itself is not redistributed. Exact unrounded grand totals and reconciliation are in the machine-readable manifest.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/grocery-refrigeration/usda-school-equipment-funding-history/). CSV, JSON, JSONL and Markdown reconstruct the same authoritative data bytes. SHA-256 `7dc8d9a41bd3fc13290e6ab30d2f60d56cb50f0b68974284dc5fbbb0cea0c21f`. JSON/JSONL use lexical strings; for numerical analysis parse monetary values as decimals, not binary floating point.

Firm Record Partners (2026). Where USDA school equipment funding was concentrated across 14 complete historical rounds (v1.0.0). Derived from USDA historical school equipment state awards workbook, page updated August 24, 2026.

## Data use

Underlying U.S. federal government funding-allocation facts are public domain. USDA official digital rights policy permits reuse of public-domain information with attribution and identifies exceptions; the relevant state-awards table is agency fiscal data and has no third-party restriction identified. FRP-authored analysis, documentation and schema are licensed CC BY 4.0 International only to the extent FRP holds rights. No raw workbook, source branding, individual school, recipient, dealer, personal record, restricted content, customer-specific or proprietary purchasing enrichment is distributed. No USDA endorsement.

[USDA digital rights and copyright policy](https://www.usda.gov/about-usda/policies-and-links).

## Use with an AI assistant

Retrieve this table and the manifest. Compare the ranked five jurisdiction labels and their share of recalculated funding among the 14 complete rounds. Exclude the two NOT_COMPARABLE rows from concentration statistics, preserve the missingness and distinguish funding allocations from procurement and actual expenditures. Cite the source date and FRP version. To identify any supplier opportunity, separately verify school awards, specifications, quote status and actual purchase decisions.
