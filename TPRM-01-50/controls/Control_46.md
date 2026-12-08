# Control 46 — RTO (<4h) and RPO (<15m) achieved

## Open public evidence directly

- [Recorded recovery timings and RTO/RPO](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/supporting/45_46_RECOVERY_REHEARSAL.md)
- [Continuity and recovery targets](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/supporting/44_46_CONTINUITY_POLICY.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **P** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Measured DB restore ~3m, cold-start app recovery 1.85s, WAL lag <60s; full-service recovery <4m achieved in isolated test.

Reviewer clarification: Source reports isolated RTO 3m 23.85s and RPO under 60s against 4h/15m targets. Original timing artifacts not independently reproduced; does not establish live alternate-site failover.

## References

- [Published policy](https://pingplusmedia.com/compliance/business-continuity-governance/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/backup-and-dr/ISOLATED_RECOVERY_REHEARSAL_AND_RTO_RPO.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: BACKUP_STATUS_20261102](../receipts/BACKUP_STATUS_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
