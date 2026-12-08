# LOG RETENTION EVIDENCE

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/logging-and-audit/LOG_RETENTION_AND_TAMPER_PROTECTION.md`, Git blob `1a315a3a466d40774a0c4b1fd760dda9bd22c175`. Historical source extract; no new test performed.

The source records restricted log file access, scheduled rotation, and centralized monitoring. Historical claims of immutable storage and retention durations require underlying configuration and execution evidence. WAL archiving is not by itself proof that security logs cannot be altered.

### Policy and operating evidence

### A. Systemd Journald Access Control
System logs are managed by `systemd-journald` with restricted filesystem permissions:
- **Location:** [log path omitted]
- **Ownership:** `root:systemd-journal`, mode `02755`
- **Non-Privileged Access Denied:** Standard unprivileged accounts and web processes cannot view, modify, or truncate system journals.

### B. Automated Rotation via Logrotate
System and service logs ([log path omitted], [log path omitted], [log path omitted]) are managed by `logrotate`:
- **Frequency:** Daily rotation with compression (`gzip`).
- **Retention:** Minimum 52 weeks (365 days) retained locally and within SIEM storage.
- **Copytruncate / Create:** New log files created with restrictive permissions (`0640`, owned by service accounts).


No independent immutability or current retention test was performed.
