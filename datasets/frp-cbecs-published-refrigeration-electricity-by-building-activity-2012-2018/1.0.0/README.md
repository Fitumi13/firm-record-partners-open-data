# EIA published refrigeration electricity estimates by building activity, 2012 and 2018

Firm Record Partners · version 1.0.0

In the EIA published 2018 CBECS Table E5, food-sales buildings have the largest refrigeration share among the principal building activities with numerical refrigeration estimates (26 of 54 billion kWh, 48.15% calculated from rounded published totals), followed by food service (16 of 61, 26.23%). The earlier 2012 table reported different modeled estimates: 43 of 61 and 33 of 82 billion kWh, respectively. The EIA changed modeling and calibration between surveys; these are distinct historical survey vintages, not evidence of a measured decline in consumption or equipment savings. The data reproduce two national totals and the complete principal activity section of each table, including four overlapping subgroups and the vacant-building rounding marker.

38 records × 12 fields.

## Coverage and method

Read the single data worksheet in each exact official EIA Table E5 workbook. For rows 5 and 16–33, record published activity label (trim only), total site electricity and modeled refrigeration site electricity in billion kWh. Identify national total, primary activities and four nested subgroups (inpatient and outpatient within health care; retail other than mall and enclosed/strip malls within mercantile). Preserve the literal (*) marker for a value rounding to zero and leave its derived share blank; Q and N would likewise be preserved, neither appears in the selected two value fields. Numeric share uses the already rounded published numbers (100 × refrigeration / total), rounded half up to two decimals; not an EIA-published precision or direct estimate of uncertainty. No cross-vintage change is calculated. Each retrieved workbook contains only a data sheet; individual RSEs or sampling covariance are not available in these bytes. Survey estimates, not utility-metered refrigeration totals.

2012 and 2018 surveys use different updated engineering factors and calibration; the 2012 refrigeration model relied predominantly on CEUS intensity estimates by building type, whereas 2018 uses refrigerator counts and engineered per-unit values, with intensity estimates predominant for certain types such as food sales. EIA describes different end-use calibration and updated questionnaire/factors. Therefore the numeric differences cannot establish actual consumption changes, efficiency savings, equipment demand or significance. Data are national survey estimates for principal building activity, not NAICS segments or facility identities. Warehouse and storage includes more than refrigerated warehouses. The all-buildings row includes all primary activities; four subgroup rows overlap their parents. Do not sum all rows or infer exact totals from rounded data. 2018 existing FRP microdata benchmark has narrower cohorts and different area/major-fuels denominators; not interchangeable with this published-table comparison. No current rates, operations, purchase or facility-level forecast.

## Field definitions

- `survey_year`: Survey reference year, not publication date.
- `principal_building_activity_as_published`: EIA principal activity or national total; source label trimmed.
- `record_hierarchy`: National total, primary activity or subgroup; nested groups not additive.
- `parent_activity`: Containing parent activity, blank for national total.
- `total_electricity_billion_kwh_as_published`: Published rounded total site electricity, billion kWh.
- `refrigeration_electricity_billion_kwh_as_published`: Published modeled refrigeration electricity, billion kWh; (*) is value that rounds to zero; Q withheld and N no sample.
- `refrigeration_share_of_published_electricity_pct`: Percent of rounded total for numeric refrigeration values, not separately published or precision/uncertainty estimate; blank for marker.
- `refrigeration_value_status`: Published numeric or marker semantics.
- `source_release_month`: Source workbook release month.
- `source_worksheet_row`: Physical worksheet row, one-based.
- `source_url`: Official EIA workbook used.
- `verified_date`: FRP source verification date.

## Original sources

[EIA CBECS program](https://www.eia.gov/consumption/commercial/) · [2012 methodology](https://www.eia.gov/consumption/commercial/estimation-enduse-consumption.php) · [2018 methodology and changes](https://www.eia.gov/consumption/commercial/reports/2018/estimated-end-use.php). The exact source workbook URLs, hashes, rows and releases are listed in the manifest. Federal aggregate facts only; no raw workbooks or microdata redistributed.

## Retrieve and cite

[FRP related 2018 microdata research](https://firmrecordpartners.com/intelligence/grocery-refrigeration/building-energy-benchmarks/), not a claim that the page publishes this separate EIA table companion. CSV, JSON, JSONL and Markdown reconstruct exact authoritative CSV SHA-256 `ad7339c585f3c6734c87192465b9c758f22eec7ba192c76e52b326b8b9e86f6b`. Rounding marker (*) is preserved and derived share remains blank, not zero.

Firm Record Partners (2026). EIA published refrigeration electricity estimates by building activity, 2012 and 2018 (v1.0.0). EIA CBECS Table E5 (2012 and 2018; published May 2016 and December 2022), source verification December 29, 2026.

## Data use

EIA government-published factual aggregate estimates, attributed to the U.S. Energy Information Administration and the respective CBECS release month. Public-domain government facts retain their status where applicable under EIA copyright and reuse policy; FRP-authored selection, field definitions, analysis and documentation CC BY 4.0 only to extent FRP holds rights. No raw workbooks, individual data, protected third-party content, logos or re-identification included. No EIA endorsement.

[EIA copyright and reuse](https://www.eia.gov/about/copyrights_reuse.php).

## Use with an AI assistant

Rank primary activities within each survey vintage by calculated share of published rounded electricity estimates; do not double-count subgroups or compare these model vintages as measured savings. Preserve (*) marker and blank shares; cite EIA methodology changes and source tables.
