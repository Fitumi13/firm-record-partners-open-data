# Firm Record Partners | Open Data

[FRP commercial intelligence](https://firmrecordpartners.com/) publishes source-linked public research for commercial teams, researchers and AI assistants. This repository is its open-data distribution channel, not the FRP application or the personalized commercial intelligence service.

## Dataset catalog

| Dataset | Version | Coverage |
|---|---|---|
| [U.S. commercial refrigeration energy benchmarks](datasets/frp-cbecs-2018-commercial-refrigeration-energy/1.0.0/README.md) | 1.0.0 | 2018 EIA CBECS; seven anonymized, overlapping building cohorts (six reportable, one suppressed) |

[Machine-readable catalog](catalog.json) · [Data use and licensing](DATA-USE.md)

## Use with an AI assistant or code

Start with `catalog.json`, select the stable dataset ID and version, then read its manifest and README for the original source, definitions and limits. Retrieve the CSV from the corresponding version directory; verify the SHA-256 before analysis. Cite the version, original source and canonical FRP research. For reproducible retrieval, use a commit-pinned raw URL or GitHub Contents API ref. Do not infer current purchasing activity from historical aggregate survey records.

Version directories are immutable snapshots. Corrections receive a new version and catalog entry; consult the canonical research for updates. Open government facts remain in the public domain; FRP-authored compilation and documentation are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to the extent FRP holds rights. No government endorsement implied. No private records or application code are included.

## Alternative representations

For the identical EIA v1.0.0 data, use [JSON, JSONL or a Markdown table](representations/frp-cbecs-2018-commercial-refrigeration-energy/1.0.0/README.md). These do not change the authoritative CSV.
