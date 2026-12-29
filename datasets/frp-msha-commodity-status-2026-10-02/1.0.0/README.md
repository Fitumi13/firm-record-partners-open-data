# U.S. archived mine counts by primary commodity and reported status, October 2026

Firm Record Partners · version 1.0.0

The same 92,028 archive mine IDs form 358 observed national commodity-status groups across 121 exact code-label pairs (including an unknown pair representing 255 records).

358 records × 7 fields.

## Coverage and method

Counts grouped nationally by exact primary SIC code and label pair and exact reported status; no geographic cross-tab. Code and label blanks are preserved as empty strings. The unknown blank pair covers 255 records; absent combinations are not zero. Several national groups are small; no identities or additional cross-tabs.

Historical archive labels, not independently verified current operations, mine production, employment, ownership, legal status today, restart, closure, purchase intent, supplier opportunity or a comprehensive universe of current mines. Archive publication October 2, 2026; original aggregate verified December 26, 2026. No live update commitment.

## Field definitions

- `primary_sic_code`: Original reported primary commodity SIC code, lexical string; leading zeros and blank preserved.
- `primary_sic_label`: Original reported commodity label; blank code/label pair is unknown, not zero.
- `reported_status`: Exact source status label; historical archive classification.
- `mine_ids`: Count of distinct archived mine IDs in this observed national code-label-status group.
- `archive_publication_date`: Date of the PUDL archived release (ISO; October 2, 2026); not the date status was reported for every mine.
- `verified_date`: Original FRP aggregate verification date (ISO; December 26, 2026); not an operating-status verification date.
- `source_url`: Exact underlying public archive pointer retained as in the original CSV.

## Original sources and verification

[U.S. Department of Labor, Mine Safety and Health Administration (MSHA); Catalyst Cooperative PUDL raw archive v81.0.0](https://zenodo.org/records/23094854). The archived mines ZIP was originally verified as 7,304,825 bytes, SHA-256 `3ddec0aebbc3fd4d70feeae0e507fd0ccee4e45516768b1a932e6e185f43fcd7`, MD5 `5ea3b944f3fb69ac37eb97356c9f4291`; independently reconciled against the preserved aggregate-only source receipt December 29. The original public FRP CSV is byte-identical to these files. No raw archive file redistributed.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/factory-expansion/us-mine-status-by-state/) and [original CSV](https://firmrecordpartners.com/intelligence/data/msha-commodity-status-2026-10-02.csv). CSV, JSON, JSONL and Markdown reconstruct exactly the same authoritative bytes, with lexical blanks preserved. SHA-256: `3defbdcaecdb24e296ac19fc7d8acdc8bd5ab1fa090581d3dfd7175bc26d28cf`.

Firm Record Partners (2026). U.S. archived mine counts by primary commodity and reported status, October 2026 (v1.0.0). Derived from U.S. DOL MSHA records, Catalyst Cooperative PUDL raw archive v81.0.0 (Oct 2, 2026).

## Data use

Underlying federal government factual records, archived by Catalyst Cooperative (PUDL raw data v81.0.0, Zenodo record 23094854, declared other-pd), retain public-domain status. Attribute MSHA/DOL and Catalyst Cooperative. FRP-authored documentation, schema and original aggregate analysis are licensed CC BY 4.0 only to the extent FRP holds rights. No source logos, raw records, mine IDs, names, precise locations, worker data, operator or controller identities, restricted records or state-by-commodity joins are included. This is not an official government publication or endorsement.

[DOL copyright policy](https://www.dol.gov/general/aboutdol/copyright); [FRP original research](https://firmrecordpartners.com/intelligence/factory-expansion/us-mine-status-by-state/).

## Example AI research task

Retrieve the CSV or Markdown table and rank reported historical counts within the stated snapshot. Keep the original archive and verification dates, exact status labels, field definitions and citations. Do not claim any individual mine is currently operating, purchasing or expanding, or join aggregated geographic and commodity data to infer facility identities.
