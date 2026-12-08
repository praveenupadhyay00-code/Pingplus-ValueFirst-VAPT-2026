# Wazuh service status and alert examples

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/public-evidence/monitoring-soc/WAZUH_SIEM_AND_AGENT_VERIFICATION.md`, source Git blob `472873af1f27368be8c87a7166a0b979a01422c6`. Historical source material, not a new test or auditor approval.

Original recorded systemd status excerpts (unit names retained; private addresses omitted). The source also contains two sanitized SSH alert records; excerpts below retain rule descriptions without account identifiers.

```text
wazuh-manager.service                 active (running)
wazuh-indexer.service                 active (running)
wazuh-dashboard.service               active (running)
pingpulse-clamav-scan.timer           active (waiting)
fail2ban.service                      active (running)

wazuh-agent.service                   active (running)
pingpulse-db-clamav-scan.timer        active (waiting)
auditd.service                        active (running)
fail2ban.service                      active (running)
```

```text
Rule: 5718 (level 5) -> 'sshd: Attempt to login using a denied user.'
Rule: 5710 (level 5) -> 'sshd: Attempt to login using a non-existent user'
```

These are historical log samples, not a current connected-agent audit or complete antivirus scan report.
