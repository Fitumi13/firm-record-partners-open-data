# Medicare dialysis certification records and reported service mix, July–October 2026

Firm Record Partners · version 1.0.0

The July and October 2026 CMS editions each report 6.85% of national dialysis certification records with no in-center hemodialysis service (513 of 7,490 and 512 of 7,471 respectively, rounded). Both cohorts report 1,460 dialysis stations within those no-in-center groups. Reported PD and home-hemodialysis training flags overlap, and neither the flags nor station counts establish actual equipment or procurement.

4 records × 12 fields.

## Coverage and method

Four national aggregate rows across two official data vintages. Unique source certification identifiers were counted privately and are not released. July archive published July 15, 2026, underlying file modified June 16; October current file modified Oct22 and published Oct28. The reported offer-of-service flags are not verified patient utilization, clinical outcomes, operating status, exclusive home-dialysis certification, or installed equipment capacity. The station counts are source-reported and not an inventory of available equipment or actual purchases. PD and home-HD-training flags overlap; the both count is explicitly a subset. Do not add the flag counts to obtain unique facilities. The two vintages are snapshots, not opening/closing counts or evidence of the effect of the later Dec18 CMS clarification. All source records counted with complete flags and numeric station counts; no missingness imputed. No state, chain, provider, or small subgroup records released. All reported subgroup counts are at least 301; aggregate comparison is not an exhaustive monthly time series. No automatic refresh promise.

## Field definitions

- `dataset_modified_date`: Source dataset modification date ISO
- `archive_or_release_date`: Official archive publication or current file release date ISO
- `source_vintage_type`: Historical archive or current dataset release at verification
- `geographic_scope`: Entire US and listed source jurisdictions, no subgeography
- `offers_in_center_hemodialysis`: Source report flag whether in-center HD offered Yes/No
- `certification_records`: Distinct Medicare dialysis certification identifiers in this group (not released)
- `reported_dialysis_stations`: Sum reported dialysis stations in this group, no operating or purchase claim
- `offers_peritoneal_dialysis_records`: Certification records offering peritoneal dialysis (PD), overlapping with home HD training
- `offers_home_hemodialysis_training_records`: Certification records offering home hemodialysis training, overlapping with PD
- `offers_both_pd_and_home_hd_training_records`: Certification records reporting both PD and home HD training (intersection subset)
- `primary_source`: Exact CMS archived dataset ZIP or current official CSV source
- `verified_date`: Independent aggregate verification date ISO

## Original sources and verification

Centers for Medicare & Medicaid Services (CMS).

- [July15 archive, June16 underlying dataset vintage](https://data.cms.gov/provider-data/sites/default/files/dataset-archives/theme/dialysis-facilities/dialysis-facilities_2026-07-15.zip): `806e4f611b6eaf53caf0a33fdb699c67fb3c510634a66e5d0eb01985e6de94b2` (2,650,579 bytes); member `23ew-n7w9_2026-06-16_DFC_FACILITY.csv` `02a7155f9797fe3194f220e765eb8ac511cbc1402e286c3e235a3157ba7cee5f` (7,263,788 bytes)
- [October22 file edition, October28 release](https://data.cms.gov/provider-data/sites/default/files/resources/610e4ab03db86f9cfac93530c3ba5a7c_1792706819/DFC_FACILITY_2.csv): `9b0232d73b8aa9628b51bc76b7246b8590daa0393ec9dfd3126171ce571469ed` (6,840,069 bytes)

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/healthcare/dialysis-service-mix-water-treatment-equipment/). CSV, JSON, JSONL and Markdown reconstruct the same authoritative CSV bytes. SHA-256: `292b55e9f358d8b65d65dc477e13f3c33a2e01755fb089882035cfe6039e7c9d`. JSON/JSONL retain lexical strings for exact reconstruction.

Firm Record Partners (2026). Medicare dialysis certification records and reported service mix, July–October 2026 (v1.0.0). Source: CMS Medicare dialysis facility public data, independently reconciled December 29, 2026.

## Data use

CMS underlying federal government aggregate facts only from the Medicare dialysis facility public data catalog and authorized archive. Reuse with source attribution and nonendorsement; no raw facility-level records, names, identifiers, addresses, geographic or chain subgroups, patient data, clinical measures, proprietary dictionary material, or commercially sensitive data. FRP-authored schema, original analysis and documentation are licensed CC BY 4.0 only to extent FRP holds rights. Underlying federal facts remain public domain.

[Official CMS data catalog program overview](https://data.cms.gov/provider-data/about/program-overview).
