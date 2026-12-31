# Reproduce the New Jersey statewide priority-list comparison

This method note accompanies the [four-record evaluation package, version 1.0.0](1.0.0/README.md). That sample is intentionally not the complete project population. It allows a developer to test record interpretation and qualification; reproducing the statewide headline requires the exact public source edition described here.

## Source edition and population

Use the [State Fiscal Year 2027 second amended Interim Environmental Financing Program Project Priority List](https://dspace.njstatelib.org/server/api/core/bitstreams/2987c063-5700-497d-a350-cbb2afa9bd67/content), submitted to the Legislature October 22, 2026, independently verified December 31, 2026. [Archive item](https://dspace.njstatelib.org/items/11e0093a-bf0b-4650-b620-f2add3571017) (From the New Jersey State Library). The inspected PDF had SHA-256 `4cea48ea1eb68b3e27af22fb4265b542b8cf5b9eddb446dd888697feccbc6423`; this is a fingerprint of the inspected edition, not permission to redistribute the PDF.

The submission letter on [one-based PDF page 5](https://dspace.njstatelib.org/server/api/core/bitstreams/2987c063-5700-497d-a350-cbb2afa9bd67/content#page=5) reports 154 additional projects that applied for financing since submission of the January 2026 original list. FRP has not independently reconciled that earlier edition or amendment-to-amendment changes.

## Reconciliation instructions

1. Obtain the exact edition separately under its applicable terms. Use one-based PDF pages 7–18 (Appendix A, alphabetical), 19–30 (Appendix A, ranked), 31–40 (Appendix B, alphabetical), and 41–50 (Appendix B, ranked).
2. Extract the source project number and Estimated Project Amount from actual project rows, including residual and Pinelands rows. Treat identifiers as text; preserve leading zeros and suffixes, normalize case, and distinguish Pinelands PL identifiers (for example, use the disambiguating audit key `PINELANDS-PL-1`). Exclude headings, group subtotals and printed totals. Reject duplicate identifiers within each presentation. Do not match by sponsor name or priority rank.
3. For each appendix, compare the alphabetical and ranked identifier sets and exact integer-USD estimated amounts by identifier; require equality before summing only one presentation. Do not combine the two presentations or sum estimates across snapshots.
4. Retain source edition, one-based page, project identifier, verification date and amount basis. A later amended list is a separate snapshot. First listing, actual event date and any subsequent lifecycle status require separately verified evidence; absence in this list is not proof of no procurement.

| Appendix | Unique project identifiers | Sum of estimated project costs |
| --- | ---: | ---: |
| A — clean water / Pinelands | 621 | $9,781,447,632 |
| B — drinking water | 474 | $5,306,217,993 |
| Total | 1,095 | $15,087,665,625 |

Both presentations reconcile by identifier and amount; the independently calculated total matches the printed grand total. These are projects seeking financing and estimated costs, not approved funding, awarded contracts, actual purchases or expenditures.

## Qualification and usage rights

Keep estimated costs, eligibility/financing-seeking status, approved financing, awarded contracts and actual expenditures separate. The four-record evaluation sample and its [manifest](1.0.0/manifest.json) carry source-specific evidence and field limitations, including unknown stages.

Only independently derived factual observations, aggregate values and attributed source pointers are presented here, not raw files, a full copied project table, or broader commercial or downstream licensing clearance. Obtain original material directly from its publisher under applicable source-specific terms. See [NJIB Conditions of Use](https://cdn.njib.gov/njib/policies/conditions_of_use.pdf), section F, and the archive's applicable rights and third-party exclusions. This note does not change the immutable sample or its conditional reuse rights, establish paid reuse, or claim full market coverage.

Independent evaluation should reproduce the result from the cited source; no blind evaluator answer key is supplied by the four-record sample.
