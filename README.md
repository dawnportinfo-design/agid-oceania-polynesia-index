# AGID Polynesia Index

AGID Polynesia index for Oceania country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-oceania-polynesia-index`
- Stage: `wave-0-index`
- Data readiness: `index-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, or private-key material.

## Scope

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, and conformance status for
Oceania address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, private keys, large GIS extracts, map tiles, or
search indexes.

## Related Repositories

- `agid-country-nu` - Niue (NU)
- `agid-country-pn` - Pitcairn Islands (PN)
- `agid-country-tk` - Tokelau (TK)
- `agid-country-wf` - Wallis and Futuna (WF)
- `agid-country-tf` - French Southern and Antarctic Lands (TF)
- `agid-country-cl-ei` - Easter Island (CL-EI)
- `agid-country-bv` - Bouvet Island (BV)

## Data Boundary

GitHub may contain synthetic fixtures, rules, manifests, source notes, and
quality gate metadata. Large geography, hydrographic datasets, building
polygons, OSM/Overture extracts, and generated caches must stay in external
content-addressed packs.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
