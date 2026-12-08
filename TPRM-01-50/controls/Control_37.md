# Control 37 — Automated encrypted backup & recovery

## Open public evidence directly

- [Recorded encrypted backup status](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/BACKUP_STATUS_20261102.md)
- [DB re-audit output (backup count caveat)](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/DB_READONLY_20261102.md)
- [Isolated recovery rehearsal report](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/supporting/45_46_RECOVERY_REHEARSAL.md)
- [Storage encryption assessment](https://github.com/praveenupadhyay00-code/Pingplus-ValueFirst-VAPT-2026/blob/main/TPRM-01-50/receipts/STORAGE_ENCRYPTION_EVIDENCE.md)

All evidence links above open public repository files. Where the underlying signed record or raw test is unavailable, the linked file states its scope and limitations.


Historical internal classification: **P** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Remote backups to Storage Box encrypted (`aes-256-cbc`); local repo1 unencrypted.

Reviewer clarification: Backup source reports encrypted offsite repository; local backup exception and inconsistent backup count retained. Restore proof requires separate evidence.

## References

- [Published policy](https://pingplusmedia.com/compliance/backup-recovery/) (source-listed URL; not revalidated in this transfer).
- Original source provenance (not a reviewer link): `docs/compliance/valuefirst-tprm-2026/public-evidence/backup-and-dr/PGBACKREST_ENCRYPTED_BACKUP_STATUS.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: BACKUP_STATUS_20261102](../receipts/BACKUP_STATUS_20261102.md)
- [Recorded receipt: DB_READONLY_20261102](../receipts/DB_READONLY_20261102.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
