# Pingplus Media | ValueFirst TPRM — 2026 reviewer evidence

**[Complete control-wise evidence index (01–50)](TPRM-01-50/README.md)** — historical source mapping, recorded technical excerpts, policy links and limitations. Existing Control 38 evidence is preserved below. No Google Sheets changes were made.

---

# Pingplus Media | ValueFirst TPRM — Control 38

**Assessment:** Internal Vulnerability Assessment and Penetration Testing (VAPT), 31 October 2026  
**Publication:** 30 November 2026  
**Scope:** Control 38 only — sanitized external evidence.

## Control question
Has the aggregator conducted internal or external VAPT (Vulnerability Assessment and Penetration Testing)?

**Response:** Yes. Pingplus Media conducted a scoped internal technical assessment in an isolated synthetic QA environment on 31 October 2026. The following records document its execution and results. This is not an independent assessor report or certification.

## Evidence index

| Evidence | Description |
|---|---|
| [01 — Technical report](01_VAPT_Technical_Report.md) | Assessment methodology, scope and observed results |
| [02 — Complete recorded test results](02_VAPT_Complete_Test_Results.csv) | All 31 recorded test rows, including initial failures and retests |
| [03 — Findings and retest register](03_Vulnerability_Findings_and_Retest.md) | Seven tracked findings and their recorded disposition |
| [04 — SHA-256 evidence manifest](04_SHA256_Evidence_Manifest.txt) | Historical integrity references for retained test artifacts |
| [05 — Assessment scope and limitations](05_Assessment_Scope_and_Limitations.md) | Boundaries, evidence limitations and disclosure exclusions |

## Recorded results
27 PASS, 3 FAIL, 1 NOT TESTED in the original 31-row matrix. Two initially failed conditions have successful targeted QA retests; the remaining failed row is an open informational hardening item. Of seven tracked findings, five were addressed within the assessed scope and two remain open (informational hardening and independent assurance).

These counts describe recorded cases, including retests, and are not a production compliance score. No active production VAPT or independent retest is claimed.

## Evidence handling
This is an external disclosure copy derived from the original internal records. Internal endpoints, source code, credentials, customer information, infrastructure identifiers and sensitive reproduction details are excluded. Original raw scan artifacts are not attached; historical hashes are references, not a claim that the underlying bytes can be verified from this repository. The original internal records remain under restricted custody.

ValueFirst acceptance is pending. No signature is represented as applied to this publication.
