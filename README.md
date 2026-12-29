# Firm Record Partners | Open Data

[FRP commercial intelligence](https://firmrecordpartners.com/) publishes source-linked public research for commercial teams, researchers and AI assistants. This repository is its open-data distribution channel, not the FRP application or the personalized commercial intelligence service.

## Dataset catalog

| Dataset | Version | Coverage |
|---|---|---|
| [U.S. commercial refrigeration energy benchmarks](datasets/frp-cbecs-2018-commercial-refrigeration-energy/1.0.0/README.md) | 1.0.0 | 2018 EIA CBECS; seven anonymized, overlapping building cohorts (six reportable, one suppressed) |
| [USDA RFSI refrigeration-scope candidates by jurisdiction](datasets/frp-usda-rfsi-refrigeration-screen-2026-12-22/1.0.0/README.md) | 1.0.0 | 57 national/jurisdiction aggregate rows; whole awards and candidate screening, not purchasing commitments |
| [USDA refrigerated warehouse counts by state](datasets/frp-nass-refrigerated-warehouse-state-benchmark-2025/1.0.0/README.md) | 1.0.0 | 50-state 2025 survey counts and separate dated FRP directory snapshot; populations not matched |
| [U.S. refrigerated warehouse capacity, 2017–2025](datasets/frp-nass-us-cold-storage-capacity-2017-2025/1.0.0/README.md) | 1.0.0 | Five USDA Oct. 1 survey vintages; 255 aggregate geography-year rows, reported capacity and withheld cells, not a current facility census |

[Machine-readable catalog](catalog.json) · [Data use and licensing](DATA-USE.md)

## Use with an AI assistant or code

Start with `catalog.json`, select the stable dataset ID and version, then read its manifest and README for the original source, definitions and limits. Retrieve the CSV from the corresponding version directory; verify the SHA-256 before analysis. Cite the version, original source and canonical FRP research. For reproducible retrieval, use a commit-pinned raw URL or GitHub Contents API ref. Do not infer current purchasing activity from historical aggregate survey records.

Version directories are immutable snapshots. Corrections receive a new version and catalog entry; consult the canonical research for updates. Open government facts remain in the public domain; FRP-authored compilation and documentation are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to the extent FRP holds rights. No government endorsement implied. No private records or application code are included.

## Alternative representations

For the identical EIA v1.0.0 data, use [JSON, JSONL or a Markdown table](representations/frp-cbecs-2018-commercial-refrigeration-energy/1.0.0/README.md). These do not change the authoritative CSV.

- [RFSI JSON/JSONL/Markdown metadata](representations/frp-usda-rfsi-refrigeration-screen-2026-12-22/1.0.0/representations-manifest.json)
- [Warehouse counts JSON/JSONL/Markdown metadata](representations/frp-nass-refrigerated-warehouse-state-benchmark-2025/1.0.0/manifest.json)
- [Warehouse capacity series JSON/JSONL/Markdown metadata](representations/frp-nass-us-cold-storage-capacity-2017-2025/1.0.0/manifest.json)

## Verified mirrors

All four datasets are immutable v1.0.0 editions. EIA is a static historical benchmark; the RFSI and warehouse-counts datasets are single frozen snapshots of periodically reported sources; the warehouse capacity series is a historical longitudinal compilation, not a live capacity or facility census. See individual documentation for observation and reporting dates.

- [EIA Zenodo version DOI](https://doi.org/10.5281/zenodo.25738415)
- [EIA Hugging Face versioned files](https://huggingface.co/datasets/firmrecordpartners/commercial-refrigeration-energy-cbecs-2018/tree/74ea66e83e4db1c4c4f59754e9c17c2264d55149)

- [RFSI Zenodo version DOI](https://doi.org/10.5281/zenodo.25739012)
- [RFSI Hugging Face versioned files](https://huggingface.co/datasets/firmrecordpartners/rfsi-refrigeration-screen-by-jurisdiction-2026-12-22/tree/4c6a8b3450c29e7c0a5ba5bd413bd05fe54469c1)
- [Warehouse-counts Zenodo version DOI](https://doi.org/10.5281/zenodo.25739036)
- [Warehouse-counts Hugging Face versioned files](https://huggingface.co/datasets/firmrecordpartners/refrigerated-warehouse-state-benchmark-2026-12-24/tree/657b8c9dac9620d53d709b1d549628813a6b9902)

[FRP refrigeration and cold chain collection on Hugging Face](https://huggingface.co/collections/firmrecordpartners/frp-refrigeration-and-cold-chain-research)

Where listed, mirror versions identify the same authoritative dataset and checksum. The warehouse capacity series has no verified external mirror link yet. New mirror links are added only after independent publication verification.
