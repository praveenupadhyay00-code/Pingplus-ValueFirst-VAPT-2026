# Control 12 — Multi-Factor Authentication (MFA) for Admins

## Open public evidence directly

- [Production MFA operator-reported acceptance](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/MFA_PRODUCTION_ACCEPTANCE_20261102.md)
- [QA MFA and revocation test results](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/recorded-tests/QA_OPERATIONAL_ACCEPTANCE_20261031.md)
- [Application re-audit transcript](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/APP_READONLY_20261102.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Enforced in production (enforcement mode); TOTP required.

Reviewer clarification: Historical runtime mode reports enforcement; source reports negative tests returning HTTP 403 and 401. Current realm and positive MFA receipts not independently verified.

## References

- [Published policy](https://pingplusmedia.com/compliance/access-control-mfa/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/identity-access/PRODUCTION_ADMIN_MFA_ENFORCEMENT_EVIDENCE.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: APP_READONLY_20261102](../receipts/APP_READONLY_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
