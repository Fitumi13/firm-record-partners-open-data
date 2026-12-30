# How EPA changed state-level lead-service-line estimates, 2024 to 2025

Firm Record Partners · Dataset ID `frp-epa-service-line-projection-methodologies-2024-2025` · Version 1.0.0 (source snapshot 2026-12-30.1) · Federal source retrieval: December 30, 2026.

## What this data can answer

EPA's 2025 revised projection places approximately 3.96 million lead and galvanized-requiring-replacement (GRR) service lines in its national estimation model. Illinois, Ohio, New York and New Jersey together account for 1,628,308 of these projected lines (41.16%). This is useful for selecting regions for further utility-level funding, procurement and contractor research; it is **not** a ranking of utility projects, confirmed purchases, work remaining, or accessible markets for a particular supplier.

EPA's 2024 publication projected approximately 9.03 million lines with lead content and reported standalone galvanized separately. The 2025 workbook measures different material categories using a different estimation method. **Do not subtract these estimates to calculate lines replaced.** The comparison documents changing estimates, not actual physical replacements.

### Buyer and researcher questions

- Which geographies contribute most to the 2025 modeled lead-plus-GRR total, and what portion is GRR versus lead?
- Which state-level allocation signals justify prioritizing verification of funding, contractor awards and remaining service-line programs?
- How do the source category definitions and estimation methods differ, and which apparent changes therefore cannot be interpreted as construction progress?

Example (2025 projection only): rank by `projected_2025_lead_and_grr`. Filter four priority geography codes, sum their subtotal and divide by the national source reference. Report it as the model's geographic concentration, not future procurement. The national source row is a separate file to prevent double counting.

## Primary evidence and chronology

1. [2024 EPA 7th DWINSA state-level workbook](https://www.epa.gov/system/files/documents/2024-05/7th-dwinsa-state-level-service-lines.xlsx), published May 2024 source path; [2024 one-time update fact sheet](https://www.epa.gov/system/files/documents/2024-05/fact-sheet_one-time-update_2024.04.30_508_compliant_1.pdf). The survey update used 2023 responses and retained prior responses where unavailable. Lead content and standalone galvanized are distinct historical categories. State source rows marked * use national data to estimate service lines in medium systems.
2. [EPA Office of Inspector General report 25-E-0002, October 21, 2024](https://www.epa.gov/office-inspector-general/report-inadequate-execution-7th-dwinsa-lead-service-line-questionnaire-led) identified inadequate execution of the survey questionnaire and inaccurate original estimates in Florida and Texas. EPA corrected the original Texas data error for FY2024 allotments; Florida remained disputed. Do not infer that the 2024 workbook contains an uncorrected Texas error. Treat 2024 figures as a historical estimate, not a verified infrastructure census.
3. [EPA January 17, 2025 allotment memorandum](https://www.epa.gov/system/files/documents/2025-01/fy25-and-fy26-lslr-allotments_01172025_0.pdf) documents the transition from the survey toward initial Lead and Copper Rule Revisions inventory reporting for revised estimates.
   Additional method references: [EPA November 2025 final allotment memo, p.2](https://www.epa.gov/system/files/documents/2025-11/fy25-dwsrf-lslr-allotments-memorandum_november-2025.pdf) documents SDWIS-based imputation; [EPA 2023 response update addendum, pp.2–4](https://www.epa.gov/system/files/documents/2025-01/update-to-the-7th-drinking-water-infrastructure-needs-survey-and-assessment-lead-service-line-information-adde_0.pdf) describes prior-response and missing Tribal data. They corroborate methodology, not replacement numerical cells.
4. [2025 EPA revised workbook](https://www.epa.gov/system/files/documents/2025-09/2025-updated-service-line-projections.xlsx) (September 2025 source path) and [November 2025 fact sheet](https://www.epa.gov/system/files/documents/2025-11/fact-sheet-2025-7th-dwinsa-update.pdf). EPA's revised model estimates missing or blank inventories as non-lead, fills missing non-lead counts with SDWIS connection information, and predicts unknown material using state-specific ratios. All projected-unknown cells are numerically zero because of modeled allocation, not because utilities have zero unknown-material lines. The workbook's numbers are from the 2025 projection release, not a December 2026 inventory.

## Coverage and method

The canonical table matches 56 geography categories by name, using the original 2024 codes for stable identifiers. One spelling crosswalk is explicit: MP is “Northern Mariana Islands” in 2024 and “Northern Marianas” in 2025. The 2024 American Indian and Alaska Native Village rows contain blank count cells and have no corresponding 2025 rows; both categories are retained with empty strings and explicit missing status. No zero imputation, named utilities, addresses or personal data are included.

Retain every 2024 and 2025 published numeric cell in the matched rows from the two designated source sheets. The dataset stores numbers as lexical strings to retain source precision, including decimal or scientific-notation values. For calculations, use exact decimal numeric conversion. Empty strings denote unavailable fields; the literal string `0` denotes a source numeric zero. Separate national totals use the exact source total rows. The tiny 2024 projection residuals between national totals and summed geography cells reflect source precision; they are preserved and listed in `validation.json`. All integer 2024 reported counts and all 2025 counts reconcile exactly.

This package is not a universal list of Tribal systems. It does not estimate replacements, funding, procurement, costs, or active awards. Current quarterly EPA inventory access was not verified directly, and system-level counts should be obtained and dated separately before drawing any commercial conclusions. Source workbook publication-path dates are not claimed to be individual inventory observation dates.

## Data and citations

- `epa-service-line-projection-methodologies-2024-2025.csv` and the [JSON, JSONL, Markdown representations](../../../representations/frp-epa-service-line-projection-methodologies-2024-2025/1.0.0/manifest.json): same 58 rows × 24 fields, verified for cell-level equivalence; CSV/JSON/JSONL/Markdown preserve missing markers and lexical precision.
- `schema.json`: field meanings and data types.
- `manifest.json`: original sources, SHA-256 checksums, dates, coverage and limitations.
- `national-reference.json`: authoritative national source totals, separate from table rows.
- `validation.json`: checks and explicit numerical reconciliation.
- `SHA256SUMS`: versioned file integrity.

For AI assistants: retrieve the canonical CSV or JSON and metadata, filter by geography code and calculate using the 2025 column and separate national reference. Cite the primary 2025 workbook and methodology fact sheet for model-based findings; cite the 2024 workbook and OIG report for historical context. Preserve publication-path dates, verification date, missingness and limitations; do not calculate a cross-year replacement delta. This dataset should guide further research, not be used as advice, final procurement intelligence, or proof of equipment purchases.

Suggested citation: Firm Record Partners (2026), *How EPA changed state-level lead-service-line estimates, 2024 to 2025*, v1.0.0. Derived from EPA federal datasets and linked methodology. No DOI assigned to this GitHub version at publication.

## Reuse

The [EPA Standard Open Data License](https://edg.epa.gov/epa_data_license.html) identifies EPA-produced data as public domain unless otherwise noted, subject to its specific exclusions. This package contains federal aggregate facts and FRP-created crosswalk/documentation; no government logos, images, third-party content, private data or customer-specific enrichment. Underlying federal facts remain public domain. CC BY 4.0 applies only to FRP-authored materials to the extent FRP holds rights. Source attribution remains essential. No EPA endorsement.

[Related FRP lead and copper rule research](https://firmrecordpartners.com/intelligence/funded-water/lead-copper-rule-2027-compliance-timeline/); the linked article is separate from this dataset. Canonical CSV SHA-256: `ba0df44149cb9c5f43bfd5363c789ab55f1a0ef914ee3a8691643ddf2f4d512a`.
