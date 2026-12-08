# Control 11 — SMPP client IP allowlisting

## Open public evidence directly

- [Firewall allowlist recorded output](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/SMPP_ALLOWLIST_RECORDED_OUTPUT.md)
- [Application re-audit transcript](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/APP_READONLY_20261102.md)
- [QA operational acceptance (observe-mode scope)](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/QA_OPERATIONAL_ACCEPTANCE_20261031.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Port 2775 strictly gated to approved customer addresses via UFW; app-level bind ACL.

Reviewer clarification: Host firewall default deny and allowlist rule count in source receipt; no peer IPs published. App-level verification is source-reported.

## References

- [Published policy](https://pingplusmedia.com/compliance/network-smpp-security/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/SMPP_PORT_2775_ALLOWLIST_VERIFICATION.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: APP_READONLY_20261102](../receipts/APP_READONLY_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
