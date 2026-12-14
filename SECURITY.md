# Security policy

This repository is a public, signed update channel. Every manifest
is ECDSA P-256 signed by HCCT seller-side tooling with a
per-product update key; clients verify signatures against a public
key embedded in the product, verify the package SHA-256 from the
signed manifest, and ignore unsigned, expired, revoked or
wrong-product data. There are no licence codes, customer data or
private keys in this repository.

Please do not open pull requests editing manifests or packages by
hand: hand edits fail signature verification by design.

## Reporting a vulnerability

Report suspected security issues via hcctbusiness.com. Please do
not post licence codes in public issues. Your records remain
accessible in every update state.
