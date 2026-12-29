# U.S. archived mine status by jurisdiction, October 2026

Firm Record Partners · version 1.0.0

Across 55 source jurisdictions, 6,591 of 92,028 distinct historical mine IDs carry the archive label Active. The US roll-up includes all 50 states and five territories.

56 records × 12 fields.

## Coverage and method

Counts grouped by reported state/territory and current status in the archived mine table, then pivoted to seven explicit status-count fields plus total. Observed absence is an explicit 0 in the jurisdiction pivot. The US total is the sum of 55 jurisdictions; never sum aggregate and subrows.

Historical archive labels, not independently verified current operations, mine production, employment, ownership, legal status today, restart, closure, purchase intent, supplier opportunity or a comprehensive universe of current mines. Archive publication October 2, 2026; original aggregate verified December 26, 2026. No live update commitment.

## Field definitions

- `jurisdiction`: Exact source jurisdiction code; US is the aggregate across the other 55 jurisdiction rows, not an additional jurisdiction.
- `total_mine_ids`: Count of distinct archive mine IDs across all seven statuses in this jurisdiction.
- `reported_active`: Count of distinct archive mine IDs carrying the exact reported status Active.
- `reported_intermittent`: Count of distinct archive mine IDs carrying the exact reported status Intermittent.
- `reported_temporarily_idled`: Count of distinct archive mine IDs carrying the exact reported status Temporarily Idled.
- `reported_nonproducing`: Count of distinct archive mine IDs carrying the exact reported status NonProducing.
- `reported_new_mine`: Count of distinct archive mine IDs carrying the exact reported status New Mine.
- `reported_abandoned`: Count of distinct archive mine IDs carrying the exact reported status Abandoned.
- `reported_abandoned_and_sealed`: Count of distinct archive mine IDs carrying the exact reported status Abandoned and Sealed.
- `archive_publication_date`: Date of the PUDL archived release (ISO; October 2, 2026); not the date status was reported for every mine.
- `verified_date`: Original FRP aggregate verification date (ISO; December 26, 2026); not an operating-status verification date.
- `source_url`: Exact underlying public archive pointer retained as in the original CSV.

## Original sources and verification

[U.S. Department of Labor, Mine Safety and Health Administration (MSHA); Catalyst Cooperative PUDL raw archive v81.0.0](https://zenodo.org/records/23094854). The archived mines ZIP was originally verified as 7,304,825 bytes, SHA-256 `3ddec0aebbc3fd4d70feeae0e507fd0ccee4e45516768b1a932e6e185f43fcd7`, MD5 `5ea3b944f3fb69ac37eb97356c9f4291`; independently reconciled against the preserved aggregate-only source receipt December 29. The original public FRP CSV is byte-identical to these files. No raw archive file redistributed.

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/factory-expansion/us-mine-status-by-state/) and [original CSV](https://firmrecordpartners.com/intelligence/data/msha-state-status-2026-10-02.csv). CSV, JSON, JSONL and Markdown reconstruct exactly the same authoritative bytes, with lexical blanks preserved. SHA-256: `11652f882429ca64bba2241cd69d7965efc91467a0c06e97423d2b7c7c96fdd5`.

Firm Record Partners (2026). U.S. archived mine status by jurisdiction, October 2026 (v1.0.0). Derived from U.S. DOL MSHA records, Catalyst Cooperative PUDL raw archive v81.0.0 (Oct 2, 2026).

## Data use

Underlying federal government factual records, archived by Catalyst Cooperative (PUDL raw data v81.0.0, Zenodo record 23094854, declared other-pd), retain public-domain status. Attribute MSHA/DOL and Catalyst Cooperative. FRP-authored documentation, schema and original aggregate analysis are licensed CC BY 4.0 only to the extent FRP holds rights. No source logos, raw records, mine IDs, names, precise locations, worker data, operator or controller identities, restricted records or state-by-commodity joins are included. This is not an official government publication or endorsement.

[DOL copyright policy](https://www.dol.gov/general/aboutdol/copyright); [FRP original research](https://firmrecordpartners.com/intelligence/factory-expansion/us-mine-status-by-state/).

## Example AI research task

Retrieve the CSV or Markdown table and rank reported historical counts within the stated snapshot. Keep the original archive and verification dates, exact status labels, field definitions and citations. Do not claim any individual mine is currently operating, purchasing or expanding, or join aggregated geographic and commodity data to infer facility identities.
