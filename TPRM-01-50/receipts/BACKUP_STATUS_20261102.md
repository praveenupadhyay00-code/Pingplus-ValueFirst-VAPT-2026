# pgBackRest backup metadata — selected recorded output

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/public-evidence/backup-and-dr/PGBACKREST_ENCRYPTED_BACKUP_STATUS.md`, source Git blob `22ef355448273d0f115ef53e26c448d9e3fd679f`. Historical source material, not a new test or auditor approval.

Backup report excerpt. Backup identifiers, WAL segment IDs, paths and provider details withheld. Source reports a successful remote backup, but the separate DB re-audit has a zero backup count; reconcile against original metadata before treating as current proof.

```text
    status: ok
    cipher: mixed
        repo1: none
        repo2: aes-256-cbc
            timestamp start/stop: 2026-10-28 07:50:44+00 / 2026-10-28 07:53:19+00
            timestamp start/stop: 2026-10-29 03:45:23+00 / 2026-10-29 03:45:54+00
            timestamp start/stop: 2026-10-30 03:45:13+00 / 2026-10-30 03:45:46+00
            timestamp start/stop: 2026-10-31 03:45:13+00 / 2026-10-31 03:45:48+00
            timestamp start/stop: 2026-11-02 03:45:12+00 / 2026-11-02 03:47:13+00
```

The source documents a local backup encryption exception. No new backup or restore was run.
