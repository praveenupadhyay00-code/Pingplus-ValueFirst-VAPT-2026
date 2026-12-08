# Control 16 — Host-based firewall default-deny

## Open public evidence directly

- [Recorded firewall results on both hosts](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/FIREWALL_BOTH_HOSTS.md)
- [Application re-audit transcript](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/APP_READONLY_20261102.md)
- [Database re-audit transcript](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/DB_READONLY_20261102.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

UFW active default-deny on APP and DB; private DB VLAN isolation.

Reviewer clarification: Selected original UFW baseline output from both hosts attached; full rule inventory withheld.

## References

- [Published policy](https://pingplusmedia.com/compliance/network-smpp-security/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/NETWORK_FIREWALL_BASELINE.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: APP_READONLY_20261102](../receipts/APP_READONLY_20261102.md)
- [Recorded receipt: DB_READONLY_20261102](../receipts/DB_READONLY_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
