# hcct-updates — HCCT signed update channel

Signed update manifests (and, for real releases, update packages)
for HCCT QMS, BioMatrix ERP, HCCT ESG, HCCT Master and HCCT Patent
systems. Published by HCCT seller-side tooling and read by each
product's built-in update checker. **Do not edit files here by
hand** — every manifest is ECDSA P-256 signed, and hand edits fail
signature verification and are ignored by clients.

## Layout

- `updates/<product>/manifest.json` — signed manifest: product,
  version, channel (stable/security), release notes (EN/繁/簡),
  package URL + SHA-256 + size, rollout percentage, expiry,
  kill-switch flag.
- `updates/<product>/packages/<product>-<version>.zip` — update
  package for a real release. Clients verify the SHA-256 from the
  signed manifest before applying anything.

Initial manifests (14 Dec 2026) name the then-current version of
each product with **rollout 0%**: the channel is open, nothing is
offered for download, and no action is needed. Their package files
are placeholders containing only a README, present so the signed
package hash resolves; they are never offered to clients.

## Signing keys

One update-signing key per product (`hcct-<product>-update-2026-12`),
separate from the activation-registry keys: an update key cannot
mint licences and a registry key cannot sign updates. Public-key
fingerprints (SHA-256 of uncompressed P-256 point):

| Product | Key ID | Fingerprint |
|---|---|---|
| qms | hcct-qms-update-2026-12 | D571:43B1:C090:0D9C:E76C:BFF4:5A1F:BA63:1ED0:F0C7:678B:9EF3:F176:B84D:0A75:69C5 |
| erp | hcct-erp-update-2026-12 | F819:7AEC:39C7:AB11:07F3:6E40:D736:5831:5428:11A8:547F:5AC9:15B8:9BA7:7F57:EDC8 |
| esg | hcct-esg-update-2026-12 | 5751:A140:6457:581E:CACD:1B29:938E:8095:21D6:63DC:6922:5B6E:D228:D47C:1361:2FCD |
| master | hcct-master-update-2026-12 | 64F5:7492:5CC4:C84F:F31E:9F71:DE1B:DCAF:A42F:5B8E:00AD:E42E:7235:A049:E2AE:C4DE |
| patent | hcct-patent-update-2026-12 | E45B:F682:8D65:C3D9:5F0D:7739:28A7:375E:6710:4DF0:C208:2EED:5B3C:5ABA:84A0:B669 |

The matching public keys are embedded in each product. Private
keys are held by HCCT under dual control and never appear here.

## Guarantees

Security updates are always free, including after a feature-update
period ends. Clients refuse unsigned, expired, revoked,
wrong-product or hash-mismatched updates, snapshot data before
switching versions, and roll back automatically on failure.
Records are never locked by an update state.

## Reporting a problem

Contact HCCT via hcctbusiness.com and quote any error code shown
by your system (HCCT-UPD-xxxx).
