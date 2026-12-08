# Application host read-only re-audit — selected transcript

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/evidence-20261102/app-reaudit-20261102.txt`, source Git blob `19eb891120ebbbee3ef9bd5b5ae53b595fcf2e92`. Historical source material, not a new test or auditor approval.

Selected original output lines; process identifiers, private paths, rollback references and connection details excluded.

```text
VALUEFIRST POST-IMPLEMENTATION PROOF; SERVER=app; UTC=20261102T092830Z
OS=ubuntu 24.04
kernel=6.8.0-124-generic
ufw active=yes
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
UFW 2775 rule count (no peers printed): 3
wazuh agent active=no
live_process_admin_mode=enforce
SHA256_bin=PASS d5d39eca4a4b18f03be04d604b1aa1882b25c4273c42af26a3cc06f0d6cdd2b5
local_http_/health=200
local_http_/api/health=200
pingpulse_fatal_panic_last_2h_count=0
RESULT: read-only data collection completed. An operator must review evidence for correctness.
```
