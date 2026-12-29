# FDA medical-device establishment roles by reported U.S. registration code, December 25, 2026 (v1.0.0)

This versioned companion to [FRP's original research](https://firmrecordpartners.com/intelligence/medical-devices/us-device-establishment-manufacturing-and-sterilization-roles/) contains aggregate distinct FEI counts for four reported registration/listing activities from the December 25, 2026 openFDA bulk export. 52 rows, 10 fields: one national US-coded reference and 51 reported geography codes (49 states, DC and Puerto Rico). Alaska was not returned in this snapshot.

| Reported role | National US-coded distinct FEIs |
|---|---:|
| Contract sterilizer | 153 |
| Contract manufacturer | 2,193 |
| Manufacturer | 5,273 |
| Specification development | 3,610 |

The roles overlap: 68 FEIs reported both contract sterilization and contract manufacturing. Do not sum the four categories or count the national row as an additional geography.

## Methodology and limitations

The two frozen public bulk archives contain 339,422 listing records, including 157,172 US-coded rows. 157,041 of those rows linked to a usable normalized FEI, covering 10,338 usable distinct FEIs across all registration roles; 131 invalid/missing FEI rows were excluded. The counts here represent whether an FEI reported a selected role, not how many devices were listed. See [manifest.json](manifest.json) for exact archive receipts, fields and definitions. The openFDA dataset page reports monthly updates; current archive URLs may later contain a new vintage.

The geography code may describe a registered facility or U.S. agent. It does not establish physical site location, distinct legal company identity, current operation, FDA device approval, availability, service capacity, supplier/customer relationships, safety or purchase intent. Zero denotes no counted FEI for that role and reported code in this source vintage; it is not proof a facility is absent. Small source-public aggregate counts must not be used to identify registrants.

## Reproduce and cite

The [authoritative CSV](fda-medical-device-roles-by-reported-code-2026-12-25.csv) is 9,298 bytes; SHA-256 `9e68e249050c1ea83190610daa6adb35efb6208cac64acca5608b66b71044325`. Preserve ordered rows/fields, UTF-8, comma delimiter, every field double-quoted, CRLF with terminal CRLF. Verify the hash after retrieving a version-pinned copy. Use [manifest.json](manifest.json) for field descriptions and [DATA-USE.md](DATA-USE.md) for licensing.

An AI assistant may compare reported role counts by code, keeping national counts separate and preserving the source date, data dictionary and limitations. Do not infer current operating capacity, individual identities or commercial intent.

Firm Record Partners, FDA medical-device establishment roles by reported U.S. registration code, December 25, 2026, dataset v1.0.0. Data provided by the U.S. Food and Drug Administration (openFDA Registration and Listing). [Official dataset](https://open.fda.gov/data/registrationlisting/); [data dictionary](https://open.fda.gov/fields/devicereglist_reference.pdf); [openFDA license](https://open.fda.gov/license/); [terms](https://open.fda.gov/terms/). Underlying FDA government factual counts retain public-domain/CC0 status as applicable. FRP-authored compilation and documentation are CC BY 4.0 only to the extent rights exist. All GMDN terms/codes/definitions and other excluded content are omitted. No FDA endorsement.

[Equivalent JSON, JSONL and Markdown representations](../../../representations/frp-fda-medical-device-roles-by-reported-code-2026-12-25/1.0.0/manifest.json) preserve all 520 data cells and the exact authoritative CSV checksum.
