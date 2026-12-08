# Control 15 — SMPP transport encryption (TLS/VPN)

## Open public evidence directly

- [Recorded TLS negotiation](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/TLS_NEGOTIATION.md)
- [QA SMPP TLS operational results](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/QA_OPERATIONAL_ACCEPTANCE_20261031.md)
- [Final QA transport qualification](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/QA_CLOSURE_20261031.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **P** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Port 2778 TLS 1.3 verified in QA; port 2775 plaintext exception gated via IP.

Reviewer clarification: Web TLS checks are attached; source documents legacy SMPP transport exception and QA TLS support.

## References

- [Published policy](https://pingplusmedia.com/compliance/network-smpp-security/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/TRANSPORT_SECURITY_AND_TLS_VERIFICATION.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: TLS_NEGOTIATION](../receipts/TLS_NEGOTIATION.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
