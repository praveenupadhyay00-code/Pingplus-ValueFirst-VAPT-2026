# Control 14 — Immediate access revocation

## Open public evidence directly

- [Password and session revocation evidence](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/PASSWORD_AND_REVOCATION_EVIDENCE.md)
- [QA session revocation test results](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/QA_OPERATIONAL_ACCEPTANCE_20261031.md)
- [Production MFA acceptance](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/MFA_PRODUCTION_ACCEPTANCE_20261102.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

JWT middleware immediately rejects inactive users; SSO session termination.

Reviewer clarification: Source reports inactive-user rejection and session termination tests; standalone raw test log not found in selected files.

## References

- [Published policy](https://pingplusmedia.com/compliance/security-awareness/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/identity-access/PASSWORD_POLICY_AND_REVOCATION_CONTROLS.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
