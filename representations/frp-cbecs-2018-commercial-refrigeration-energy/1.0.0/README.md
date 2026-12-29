# Equivalent dataset representations — v1.0.0

For researchers and AI agents who cannot extract rows from CSV viewers. These are exact string-preserving representations of the [authoritative CSV](../../../datasets/frp-cbecs-2018-commercial-refrigeration-energy/1.0.0/commercial-refrigeration-energy-cbecs-2018.csv), **not new observations or revisions**. See its [methodology and source](../../../datasets/frp-cbecs-2018-commercial-refrigeration-energy/1.0.0/README.md).

- [JSON with field order and records](commercial-refrigeration-energy-cbecs-2018.json)
- [JSON Lines](commercial-refrigeration-energy-cbecs-2018.jsonl)
- [Markdown table with values](commercial-refrigeration-energy-cbecs-2018.md)
- [Representation metadata and byte-level checksums](manifest.json)

All three independently reconstruct the original 2,010-byte CSV with SHA-256 `f789fc9c7e9e5bb8eb112ff564439c2a6ab2b7462f11ac0c05f03a3f662ed717`. Treat empty cells as withheld rather than zero and preserve all units, field order and verification dates. This is a controlled retrieval experiment; no claim of adoption or improved ranking.

[Licensing and data use](../../../DATA-USE.md): FRP-authored compilation and documentation CC BY 4.0 to the extent rights exist; underlying EIA facts remain public domain.
