# Control 11 — SMPP client IP allowlisting

Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Port 2775 strictly gated to approved customer addresses via UFW; app-level bind ACL.

Reviewer clarification: Host firewall default deny and allowlist rule count in source receipt; no peer IPs published. App-level verification is source-reported.

## References

- [Published policy](https://pingplusmedia.com/compliance/network-smpp-security/) (source-listed URL; not revalidated in this transfer).
- Private source evidence: `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/SMPP_PORT_2775_ALLOWLIST_VERIFICATION.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: APP_READONLY_20261102](../receipts/APP_READONLY_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
