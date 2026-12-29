# U.S. mine labor-hours threshold sensitivity, 2024–2025

Both sensitivity versions produce 94 initial Q1 flags. Of 92 Q2-comparable flags, 35 (38.04%) are below the lower 125% Q2 threshold and 57 (61.96%) meet it. The other two initial flags remain untestable. The estimates describe persistence of a reporting threshold only, not accuracy in predicting a purchase.

Dataset ID `frp-msha-national-labor-hours-sensitivity-2024-2025`, v1.0.0. [FRP research](https://firmrecordpartners.com/intelligence/factory-expansion/mine-labor-hours-purchasing-signals/). [Source archive](https://zenodo.org/records/23094854).

Historical selected national cohort. Eligibility: 2024 Q1 observed reported hours at least 1,000; 2025 Q1 observed. Initial flag: 2025 Q1 at least 150% of 2024 Q1 and at least 5,000 additional hours. Later comparison requires 2024 and 2025 Q2 observed and 2024 Q2 at least 1,000 hours; lower threshold is 2025 Q2 at least 125% of 2024 Q2. Available-numeric version sums available numeric source values, no zero imputation. Strict complete-case excludes mines with any missing reported hour value across the four comparison quarters. Four missing source-hour fields (two 2025 Q1, two 2025 Q2) affect one unflagged mine; neither flagged cohort changes. Both versions overlap and must never be added. The lower Q2 threshold differs from the Q1 flag rule.

Selected historical reporting cohort, not a representative census of active mines. No purchase outcomes were tested: 35/92 is not a false-positive rate, 57/92 not a confirmed restart/expansion rate. Reporting changes are not verified current activity, facility capacity, procurement, spend, supplier opportunity or purchasing intent. No individual IDs, actual hours, mine or operator names, locations, worker data or raw source records are included. No future refresh promised.

Underlying federal government facts remain public domain; the Catalyst Cooperative PUDL raw archive v81.0.0 declares other-pd. Attribute U.S. Department of Labor, Mine Safety and Health Administration (MSHA), and Catalyst Cooperative. FRP-authored documentation, schema and original aggregate analysis are licensed CC BY 4.0 International only to the extent FRP holds rights. No agency endorsement, raw archive, source logos or individual records redistributed.

| sensitivity_version | eligible_mine_count | not_flagged_count | flagged_count | q2_comparable_flagged_count | q2_untestable_flagged_count | below_lower_q2_threshold_count | met_lower_q2_threshold_count | archive_publication_date | original_aggregate_verification_date | source_url |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| available_numeric_hours | 6865 | 6771 | 94 | 92 | 2 | 35 | 57 | 2026-10-02 | 2026-12-26 | https://zenodo.org/records/23094854 |
| strict_complete_case | 6864 | 6770 | 94 | 92 | 2 | 35 | 57 | 2026-10-02 | 2026-12-26 | https://zenodo.org/records/23094854 |
