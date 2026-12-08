# Control 16 — Host-based firewall default-deny

Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

UFW active default-deny on APP and DB; private DB VLAN isolation.

Reviewer clarification: Selected original UFW baseline output from both hosts attached; full rule inventory withheld.

## References

- [Published policy](https://pingplusmedia.com/compliance/network-smpp-security/) (source-listed URL; not revalidated in this transfer).
- Private source evidence: `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/NETWORK_FIREWALL_BASELINE.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: APP_READONLY_20261102](../receipts/APP_READONLY_20261102.md)
- [Recorded receipt: DB_READONLY_20261102](../receipts/DB_READONLY_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
