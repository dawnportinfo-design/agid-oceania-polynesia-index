# AGID Polynesia Index

AGID Polynesia index for Oceania country and territory repository coordination.

## Status

- Owner: `dawnportinfo-design`
- Repository: `agid-oceania-polynesia-index`
- Stage: `wave-0-index`
- Index readiness: `index-ready`
- Country data readiness: `sample-ready`
- Privacy: no raw personal address, recipient, precise private coordinate, witness, proof-secret, or private-key material.

## Scope

The Polynesia index tracks island and atoll address infrastructure, no-postal-code or postal-weak regions, ferry and aviation links, and multilingual naming.

This repository is an AGID coordination index. It stores repository pointers,
safe source policy, postal status, quality gates, conformance status, and
special-region display policy for Oceania address infrastructure.

It does not store private delivery addresses, recipient records, precise private
coordinates, witness material, proof secrets, private keys, large GIS extracts,
map tiles, search indexes, routing networks, or carrier operational datasets.

## Related Repositories

- `agid-country-nu` - Niue (NU)
- `agid-country-pn` - Pitcairn Islands (PN)
- `agid-country-tk` - Tokelau (TK)
- `agid-country-wf` - Wallis and Futuna (WF)
- `agid-country-tf` - French Southern and Antarctic Lands (TF)
- `agid-country-cl-ei` - Easter Island (CL-EI)
- `agid-country-bv` - Bouvet Island (BV)

## Data Boundary

GitHub may contain synthetic fixtures, rules, manifests, source notes, postal
status, repository placement, and quality gate metadata. Large geography,
hydrographic datasets, building polygons, OSM/Overture extracts, routing
networks, map tiles, search indexes, and generated caches must stay in external
content-addressed packs.

## Country And Territory Creation Policy

Physical country repositories are created only when they have enough content to
be useful: README, manifest, postal status, source policy, quality gates,
synthetic tests, no-raw-address guardrails, and a maintainer path. Planned child
repositories stay in this index until data volume, ownership, or pull-request
pressure justifies a split.

## Island, Maritime, And Remote Delivery Policy

Oceania packs can include island, atoll, ferry, aviation, maritime-adjacent,
remote, polar, no-postal-code, and postal-weak delivery modes. These modes must
be represented as technical address infrastructure and never as publication of
personal addresses or precise private coordinates.


## Special Region Policy

AGID repository placement is a technical address-data organization rule. It does
not imply sovereignty, recognition, or territorial ownership. Disputed, de
facto, overseas, island, desert, polar, maritime, or special regions must carry
explicit source, license, canonical region, and display policy before data
publication.

## Validation

The repository includes JSON manifests and a lightweight GitHub Actions workflow
that validates JSON files. Public release content must pass AGID no-raw-address
review before data publication.
