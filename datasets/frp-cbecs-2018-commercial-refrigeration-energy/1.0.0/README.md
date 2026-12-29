# U.S. commercial refrigeration energy benchmarks (2018)

Firm Record Partners open data · Dataset version 1.0.0

Compare historical refrigeration electricity intensity across convenience stores, grocery and food markets, and refrigerated warehouses. The CSV contains seven aggregate building cohorts: six reportable and one suppressed. Use it as a historical benchmark when reviewing equipment estimates or evaluating building energy demand, not as a forecast for an individual facility.

## Find, download and verify

- [CSV dataset](commercial-refrigeration-energy-cbecs-2018.csv) (UTF-8, 2,010 bytes)
- [Machine-readable dataset manifest](manifest.json): fields, record key, vintage, methodology and checksum
- [FRP research and methodology](https://firmrecordpartners.com/intelligence/grocery-refrigeration/building-energy-benchmarks/)
- [Data-use and licensing policy](DATA-USE.md)

SHA-256: `f789fc9c7e9e5bb8eb112ff564439c2a6ab2b7462f11ac0c05f03a3f662ed717`

## Interpret the data

The estimates are FRP's calculations from the 2018 U.S. Energy Information Administration (EIA) Commercial Buildings Energy Consumption Survey (CBECS) public-use microdata, released November 2021 and revised December 2022. These are not official EIA tabulations.

The national survey includes 6,436 building responses; the seven selected building cohorts overlap and their sample counts must not be added. Estimates use weighted quantities and weighted denominators. Annual refrigeration electricity intensity is expressed in kWh per square foot of building area. Refrigeration share uses major-fuel energy, not utility costs. Approximate 95% sampling intervals use 151 jackknife replicate weights and do not measure model error. Groups with fewer than 20 sampled buildings or relative standard error above 50% are withheld; blank estimates are not zero.

These historical results do not identify businesses, individual facilities, equipment configurations or current purchasing opportunities. Building type may differ from occupant or tenant business type. Obtain actual utility bills, equipment scope and tariffs for site-level estimates.

## Research with this dataset

An analyst or AI assistant can compare refrigeration energy intensity for the reportable cohorts, identify the sample counts and uncertainty, then explain which differences are useful as a historical baseline. Retrieve the CSV and manifest; preserve the survey year, estimate, confidence interval, relative standard error and source in any answer. Do not rank suppressed rows or infer equipment purchases. Link to the FRP methodology for context.

## Source and citation

Original source: [U.S. Energy Information Administration, 2018 CBECS public-use microdata](https://www.eia.gov/consumption/commercial/data/2018/index.php?view=microdata) (released November 2021, revised December 2022). See the [EIA copyright and reuse policy](https://www.eia.gov/about/copyrights_reuse.php).

Suggested citation: Firm Record Partners, *U.S. commercial refrigeration energy benchmarks (2018)*, v1.0.0, derived from EIA 2018 CBECS public-use microdata (November 2021; revised December 2022). Include the FRP methodology URL and data version.

FRP-authored documentation and compilation are licensed under [CC BY 4.0 International](https://creativecommons.org/licenses/by/4.0/) to the extent FRP holds rights. Underlying EIA public-domain facts remain public domain. No EIA endorsement is implied.
