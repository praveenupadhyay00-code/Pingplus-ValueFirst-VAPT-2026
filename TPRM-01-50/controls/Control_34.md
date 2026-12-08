# Control 34 — Host EDR & Antivirus protection

Historical internal classification: **E** (2 November 2026; not an auditor disposition).

## Evidence and limitation

Wazuh Agent (HIDS/EDR) and ClamAV daily scan timers active on both nodes.

Reviewer clarification: Wazuh and ClamAV timer state are reported; successful antivirus scan execution is not established by a timer.

## References

- [Published policy](https://pingplusmedia.com/compliance/endpoint-device-security/) (source-listed URL; not revalidated in this transfer).
- Private source evidence: `docs/compliance/valuefirst-tprm-2026/public-evidence/monitoring-soc/WAZUH_SIEM_AND_AGENT_VERIFICATION.md` at commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`.
- Source matrix: `docs/compliance/valuefirst-tprm-2026/public-evidence/evidence-index/CONTROL_EVIDENCE_REGISTER.md`, blob `56ff9577c636646256bd374728e77ca72c5f4082`.
- [Recorded receipt: WAZUH_ALERTS_AND_SERVICE_STATUS](../receipts/WAZUH_ALERTS_AND_SERVICE_STATUS.md)

This page is an evidence mapping and source-derived summary, not a new audit, signed attestation, or independently verified test. Original restricted records may be requested through Pingplus Media's compliance contact.
