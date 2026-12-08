# Control 15 — SMPP transport encryption (TLS/VPN)

Historical internal classification: **P** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Port 2778 TLS 1.3 verified in QA; port 2775 plaintext exception gated via IP.

Reviewer clarification: Web TLS checks are attached; source documents legacy SMPP transport exception and QA TLS support.

## References

- [Published policy](https://pingplusmedia.com/compliance/network-smpp-security/) (source-listed URL; not revalidated in this transfer).
- Private source evidence: `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/TRANSPORT_SECURITY_AND_TLS_VERIFICATION.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: TLS_NEGOTIATION](../receipts/TLS_NEGOTIATION.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
