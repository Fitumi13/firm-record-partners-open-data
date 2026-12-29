# U.S. biofuel production capacity by nationally reported fuel category, January 1, 2026

Firm Record Partners · version 1.0.0

In the EIA rounded capacity inventory, ethanol accounts for 18,439 million gallons per year across 189 source records; biodiesel for 1,970 across 45; and renewable diesel and other biofuels for 4,970 across 19. The source measures reported capacity, not production or facility purchases.

3 records × 9 fields.

## Coverage and method

Three national category aggregates from the Form EIA-819 publicly reported production capacity inventory, as of January 1, 2026, released September 24, 2026. Sum the displayed rounded Capacity (MMgal/yr) field within each reported facility type. These sum the rounded plant-file values and are not a substitute for more precise EIA aggregate values. Nameplate or reported production capacity is not measured output, utilization, actual operating status, sales, purchasing requirements or procurement. Inventory records count distinct literal source records within each fuel category, not unique legal businesses or independently verified operating facilities. Represented state counts overlap across categories and are not additive. The underlying official workbook includes source rows; FRP release includes solely three national aggregate categories; no facility or state-level records are distributed. This is a newly normalized national-only representation of the research, not an existing website CSV. Annual source reporting exists; this is a fixed historical benchmark, no future update promise.

## Field definitions

- `fuel_category`: Exact reported source facility-type label, unique national category key
- `measurement_date`: Inventory measurement date (ISO)
- `release_date`: Official report release date (ISO)
- `geographic_scope`: United States national aggregate only
- `reported_capacity_mmgal_per_year`: Sum of displayed rounded capacity in million gallons per year, integer
- `inventory_records`: Literal distinct source facility records in category, not legal entities
- `represented_states`: Count of distinct reported state labels in category; not additive across categories
- `primary_source`: Original EIA workbook source URL
- `verified_date`: Original research verification date (ISO); rechecked independently December 29, 2026

## Original sources and verification

U.S. Energy Information Administration (EIA). [Original report](https://www.eia.gov/biofuels/capacity/).

- [Official plant-level workbook privately aggregated by national fuel category; published September 24, 2026](https://www.eia.gov/biofuels/capacity/biofuelscapacity.xlsx): `827bbc14c36ff90efc2b43d445ec33263ed4ceae09f78d8a551e09aee7a7b560` (22,297 bytes)

## Retrieve and cite

[FRP original research](https://firmrecordpartners.com/intelligence/power-projects/us-biofuel-capacity-by-state-and-type/). CSV, JSON, JSONL and Markdown reconstruct the same authoritative CSV bytes. SHA-256: `d67a266e363400d0560a9411fde2a77a7243883d0c8c2fdd7e401f72e796bd2b`. JSON/JSONL retain lexical strings for exact reconstruction.

Firm Record Partners (2026). U.S. biofuel production capacity by nationally reported fuel category, January 1, 2026 (v1.0.0). Source: EIA Form EIA-819, official inventory as of January 1, 2026, released September 24, 2026; independently reconciled December 29, 2026.

## Data use

EIA government factual national aggregates only; EIA official copyright/reuse policy permits use and distribution of its data with source attribution unless otherwise noted. No copied source narrative, third-party licensed content, individual facility or legal entity names, location rows, state-level capacity, asset schedules, personal or customer-specific data. FRP-authored structure, documentation and original synthesis licensed CC BY 4.0 only to extent FRP holds rights. Underlying government facts remain public domain. No government endorsement.

[Official EIA reuse policy](https://www.eia.gov/about/copyrights_reuse.php).
