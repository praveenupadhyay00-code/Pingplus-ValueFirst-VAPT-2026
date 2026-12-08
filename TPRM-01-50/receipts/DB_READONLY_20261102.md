# Database host read-only re-audit — selected transcript

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/evidence-20261102/db-reaudit-20261102.txt`, source Git blob `30251dc77578f530a4eaeb6c2f341810bc7d5891`. Historical source material, not a new test or auditor approval.

Selected original output lines. The reported backup count is zero in this receipt; this alone does not establish a successful backup. See separate backup report extract.

```text
VALUEFIRST POST-IMPLEMENTATION PROOF; SERVER=db; UTC=20261102T092844Z
OS=ubuntu 24.04
kernel=6.8.0-147-generic
ufw active=yes
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
UFW 2775 rule count (no peers printed): 0
wazuh agent active=yes
postgresql active=yes
status_code=0
repo2_cipher_type=aes-256-cbc
repo2_backup_count=0
NOTE: historical repo1 unencrypted under pgBackRest remains an exception, regardless of repo2 status.
RESULT: read-only data collection completed. An operator must review evidence for correctness.
```
