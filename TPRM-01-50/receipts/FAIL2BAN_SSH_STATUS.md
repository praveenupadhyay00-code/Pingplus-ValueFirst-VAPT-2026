# Fail2ban SSH jail — recorded status

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/public-evidence/monitoring-soc/FAIL2BAN_INTRUSION_PREVENTION_STATUS.md`, source Git blob `e97590cddf09c2b4a1424cd77664dc22db3680f3`. Historical source material, not a new test or auditor approval.

Historical SSH jail status, not proof of SMPP coverage.

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 7
|  |- Total failed:     16917
|  `- Journal matches:  _SYSTEMD_UNIT=sshd.service + _COMM=sshd
`- Actions
   |- Currently banned: 0
   |- Total banned:     1052
   `- Banned IP list:   [DYNAMICALLY ROTATED - ATTACKER IPS OMITTED]
```
