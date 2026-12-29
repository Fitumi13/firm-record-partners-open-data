# CMS iQIES ASC certification archive aggregate counts, Q4 2025 and Q3 2026

Firm Record Partners · version 1.0.0

Q3 2026 iQIES archive reports 8,492 ASC-coded rows versus 8,289 Q4 2025. Of Q3 rows, 6,665 have literal Not Available termination field (78.5%); 1,827 are the derived remainder and were not individually adjudicated. All-provider archive counts changed from 58,001 to 100,334 as four more provider categories were included. The 203-row difference is not verified net openings or an operating-facility census.

6 records × 8 fields.

## Coverage and method

Six national aggregate metric records, not a provider-directory release. Exact fixed archive Q4 2025 October–December and Q3 2026 July–September. Provider type 11 = ASC, and Q3 filter uses literal termination value Not Available. CMS methodology includes active and certain previously terminated providers, including termination after January 1, 2000; a missing termination value does not establish active operation, nor does the arithmetic residual establish termination. The four additional provider types in Q3 alter the all-provider denominator, so the 203 additional ASC rows do not measure net facility openings. Archive rows are not necessarily unique facilities or current operating establishments; no row-level dedup or ownership/capacity/procurement inference. Separate calendar-year 2024 CMS Fast Facts 6,410 and MedPAC 6,436 are not included in this archive comparison or interchangeable. The first five counts are official API found_rows; the final 1,827 is derived by subtracting 6,665 from 8,492 and has both input URLs. Secondary source field Not applicable for direct API measures is an explicit structural missingness marker, not an agency value or zero. Dates are official catalog modified dates, not observation dates or actual changes. Fixed historical snapshot, no future refresh promised. No row-level files acquired.

## Field definitions

- `archive_vintage`: Source archive quarter (not live observation)
- `measure`: Normalized measure label; all provider/ASC type11/literal missing or unadjudicated remainder
- `reported_or_derived_count`: Exact official found_rows or explicitly derived remainder
- `measure_type`: Official direct or FRP arithmetic derivation
- `primary_stats_url`: Exact primary API stats URL
- `secondary_stats_url_if_derived`: Exact subtracting input API URL when derived; Not applicable for direct counts
- `catalog_modified_date`: Source catalog modified date, not event date
- `independent_verification_date`: Independent verification observation date (ISO)

## Original sources and verification

Centers for Medicare & Medicaid Services (CMS).

- [q4-all official aggregate stats](https://data.cms.gov/data-api/v1/dataset/b3f5bd56-a1a7-4e23-a3ae-214873a3fb1b/data/stats): `f4479e58933f2095da75b2b6ab420d1f1155e961836d76cffb1246f292f4e747` (39 bytes)
- [q4-asc official aggregate stats](https://data.cms.gov/data-api/v1/dataset/b3f5bd56-a1a7-4e23-a3ae-214873a3fb1b/data/stats?filter%5Bprvdr_type_id%5D=11): `4cb158b70bad5b2d2d2ee1d3f98a2fd106479ba681578f2154db8bfdf46176db` (38 bytes)
- [q3-all official aggregate stats](https://data.cms.gov/data-api/v1/dataset/8b2c0a70-7e47-4b0f-a592-e51eb315cead/data/stats): `0b651b3c8b42b3130a4b89dfc49fb12f8af73905cedba0121c499c521a629524` (41 bytes)
- [q3-asc official aggregate stats](https://data.cms.gov/data-api/v1/dataset/8b2c0a70-7e47-4b0f-a592-e51eb315cead/data/stats?filter%5Bprvdr_type_id%5D=11): `59cc89beb42c4693acd1246663658f9c3c82073fb8cda5006951cb3134500f0a` (39 bytes)
- [q3-missing official aggregate stats](https://data.cms.gov/data-api/v1/dataset/8b2c0a70-7e47-4b0f-a592-e51eb315cead/data/stats?filter%5Bprvdr_type_id%5D=11&filter%5Btrmntn_exprtn_dt%5D=Not%20Available): `28237823a236d05efc25d5c4eba9caf191be7f251130be4b15f15b422cef8d30` (39 bytes)

[Official machine-readable CMS data catalog](https://data.cms.gov/data.json) exact fixed Q4 and Q3 distributions carry government-works license. [CMS official methodology](https://data.cms.gov/sites/default/files/2026-01/iQIES%20POS%20methodology.pdf).

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/healthcare/medicare-ambulatory-surgery-center-certification-records/). CSV, JSON, JSONL and Markdown reconstruct the same authoritative CSV bytes. SHA-256: `b4a4104da1c6fcf8d4d067f44c2d070a5d7c9910d633bacbe8a04a50b71c658a`. JSON/JSONL retain lexical strings and explicit structural missingness markers.

Firm Record Partners (2026). CMS iQIES ASC certification archive aggregate counts, Q4 2025 and Q3 2026 (v1.0.0). Source: CMS official fixed iQIES POS aggregate APIs and catalog metadata, rechecked December 29, 2026.

## Data use

The official CMS machine-readable data catalog explicitly licenses the exact Q4 2025 and Q3 2026 fixed dataset API and CSV distributions as U.S. government works. This package uses only five aggregate API statistics and one arithmetic residual, not source row files, names, personal/provider IDs, facility locations, clinical information, specialty counts, proprietary FRP enrichment or restricted data. FRP-authored schema, documentation and synthesis licensed CC BY 4.0 only to extent FRP holds rights; government facts remain public domain. No CMS endorsement.

[Official government work policy](https://www.usa.gov/government-works).
