# ValueFirst TPRM — controls 01–50

Source snapshot: 2 November 2026, Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`. Published 8 December 2026 as a reviewer-facing historical evidence extract. The existing Control 38 material remains in the repository root. The source register has 21 E / 27 P / 2 G; these are historical internal classifications, not current compliance scores or ValueFirst acceptance. Missing original artifacts are explicitly identified, not fabricated. No production testing or Google Sheets edits were performed.

[Public policy mapping](POLICY_INDEX.md) · [Publication and scope notice](PUBLICATION_NOTES.md) · [Recorded technical receipts](receipts/)

| Control | Requirement | Historical state | Evidence |
|---|---|---|---|
| 01 | Registered entity / business presence in India | E | [Control 01](controls/Control_01.md) |
| 02 | Signed Tanla/ValueFirst DPA | P | [Control 02](controls/Control_02.md) |
| 03 | Approved ISMS policy | E | [Control 03](controls/Control_03.md) |
| 04 | ISO/IEC 27001:2022 Certification | E | [Control 04](controls/Control_04.md) |
| 05 | Employee ISMS awareness training | P | [Control 05](controls/Control_05.md) |
| 06 | Security & privacy risk register | P | [Control 06](controls/Control_06.md) |
| 07 | Risk treatment periodic review | P | [Control 07](controls/Control_07.md) |
| 08 | Management escalation of critical risks | E | [Control 08](controls/Control_08.md) |
| 09 | Password complexity & 90-day change policy | P | [Control 09](controls/Control_09.md) |
| 10 | Default credentials eliminated | E | [Control 10](controls/Control_10.md) |
| 11 | SMPP client IP allowlisting | E | [Control 11](controls/Control_11.md) |
| 12 | Multi-Factor Authentication (MFA) for Admins | E | [Control 12](controls/Control_12.md) |
| 13 | Periodic access rights review | P | [Control 13](controls/Control_13.md) |
| 14 | Immediate access revocation | E | [Control 14](controls/Control_14.md) |
| 15 | SMPP transport encryption (TLS/VPN) | P | [Control 15](controls/Control_15.md) |
| 16 | Host-based firewall default-deny | E | [Control 16](controls/Control_16.md) |
| 17 | IDS/IPS and WAF protection | P | [Control 17](controls/Control_17.md) |
| 18 | Native SMPP TLS/SSL support | E | [Control 18](controls/Control_18.md) |
| 19 | Modern TLS 1.2+ enforced | E | [Control 19](controls/Control_19.md) |
| 20 | Plaintext SMPP disabled or restricted | E | [Control 20](controls/Control_20.md) |
| 21 | Sensitive data & OTP masking | P | [Control 21](controls/Control_21.md) |
| 22 | Encrypted message archives at rest | P | [Control 22](controls/Control_22.md) |
| 23 | Abnormal traffic & abuse alerts | P | [Control 23](controls/Control_23.md) |
| 24 | Detailed delivery & CDR audit logs | E | [Control 24](controls/Control_24.md) |
| 25 | Tamper-protected rotated logs | P | [Control 25](controls/Control_25.md) |
| 26 | Automated log anomaly detection | E | [Control 26](controls/Control_26.md) |
| 27 | Monthly security log review | P | [Control 27](controls/Control_27.md) |
| 28 | 24x7 Security Operations Center (SOC) | P | [Control 28](controls/Control_28.md) |
| 29 | Documented incident response plan | E | [Control 29](controls/Control_29.md) |
| 30 | Customer breach notification SLA | G | [Control 30](controls/Control_30.md) |
| 31 | Incident response roles & ownership | E | [Control 31](controls/Control_31.md) |
| 32 | Incident tabletop exercise in 12m | P | [Control 32](controls/Control_32.md) |
| 33 | OS & dependency vulnerability patching | P | [Control 33](controls/Control_33.md) |
| 34 | Host EDR & Antivirus protection | E | [Control 34](controls/Control_34.md) |
| 35 | Admin portal MFA & network ACLs | P | [Control 35](controls/Control_35.md) |
| 36 | Privileged Access Management (PAM) | G | [Control 36](controls/Control_36.md) |
| 37 | Automated encrypted backup & recovery | P | [Control 37](controls/Control_37.md) |
| 38 | Internal or independent VAPT | E | [Control 38](controls/Control_38.md) |
| 39 | Annual VAPT schedule & policy | E | [Control 39](controls/Control_39.md) |
| 40 | VAPT remediation tracking & closure | E | [Control 40](controls/Control_40.md) |
| 41 | Carrier & sub-aggregator inventory | E | [Control 41](controls/Control_41.md) |
| 42 | Security review of downstream parties | P | [Control 42](controls/Control_42.md) |
| 43 | Mandatory subprocessor security clauses | P | [Control 43](controls/Control_43.md) |
| 44 | Alternate DC / failover plan | P | [Control 44](controls/Control_44.md) |
| 45 | Documented BCP/DR testing | P | [Control 45](controls/Control_45.md) |
| 46 | RTO (<4h) and RPO (<15m) achieved | P | [Control 46](controls/Control_46.md) |
| 47 | Corporate email authentication (SPF/DMARC) | P | [Control 47](controls/Control_47.md) |
| 48 | Corporate email MFA enforced | P | [Control 48](controls/Control_48.md) |
| 49 | Corporate MDM solution deployed | P | [Control 49](controls/Control_49.md) |
| 50 | Remote account wipe & session revocation | P | [Control 50](controls/Control_50.md) |


## Supporting source documents and extracts

- [03_ISMS_POLICY.md](supporting/03_ISMS_POLICY.md)
- [29_31_INCIDENT_RESPONSE_POLICY.md](supporting/29_31_INCIDENT_RESPONSE_POLICY.md)
- [21_25_DATA_RETENTION_POLICY.md](supporting/21_25_DATA_RETENTION_POLICY.md)
- [44_46_CONTINUITY_POLICY.md](supporting/44_46_CONTINUITY_POLICY.md)
- [04_CERTIFICATION_RECORD.md](supporting/04_CERTIFICATION_RECORD.md)
- [39_ANNUAL_VAPT_SCHEDULE.md](supporting/39_ANNUAL_VAPT_SCHEDULE.md)
- [45_46_RECOVERY_REHEARSAL.md](supporting/45_46_RECOVERY_REHEARSAL.md)
- [06_08_RISK_GOVERNANCE.md](supporting/06_08_RISK_GOVERNANCE.md)
- [05_08_13_27_28_32_OPERATING_RECORDS.md](supporting/05_08_13_27_28_32_OPERATING_RECORDS.md)
- [02_30_41_43_THIRD_PARTY_GOVERNANCE.md](supporting/02_30_41_43_THIRD_PARTY_GOVERNANCE.md)
- [38_40_VAPT_DISPOSITION.md](supporting/38_40_VAPT_DISPOSITION.md)

## Additional recorded execution report excerpts

- [QA_OPERATIONAL_ACCEPTANCE_20261031.md](recorded-tests/QA_OPERATIONAL_ACCEPTANCE_20261031.md)
- [QA_INITIAL_BLOCKED_RESULTS_20261030.md](recorded-tests/QA_INITIAL_BLOCKED_RESULTS_20261030.md)
- [TESTLAB_RETENTION_20261031.md](recorded-tests/TESTLAB_RETENTION_20261031.md)
- [QA_CLOSURE_20261031.md](recorded-tests/QA_CLOSURE_20261031.md)
- [MFA_PRODUCTION_ACCEPTANCE_20261102.md](recorded-tests/MFA_PRODUCTION_ACCEPTANCE_20261102.md)

The original VAPT matrix and raw-artifact hash references are in the repository root. Separate raw files named in the manifest were stored outside Git; they have not been recovered from the source tree. A hash is not the raw artifact.
