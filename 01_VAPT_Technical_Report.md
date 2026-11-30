# Internal VAPT technical report — Control 38

**Assessment date:** 31 October 2026  
**Assessment type:** Internal technical assessment  
**Publication date:** 30 November 2026 (sanitized external copy)  
**Environment:** Isolated synthetic QA; not an active production penetration test.

## Objective and methodology
The assessment combined scoped network enumeration, TLS configuration analysis, non-destructive web vulnerability templates, authenticated synthetic messaging tests, tenant authorization and session invalidation checks, database safety checks and browser workflow verification. Tools recorded include Nmap 7.97, testssl.sh 3.2rc4 (inventory), Nuclei 3.11.1, OpenSSL, Go integration tests and Playwright. Some original receipts do not retain exact commands, template coverage, versions or numeric exit codes.

## Observed results

| Test area | Recorded outcome |
|---|---|
| Network exposure | Selected internal QA services enumerated; point-in-time scope only. |
| TLS protocol security | Obsolete protocols not offered in recorded web scan; TLS 1.2/1.3 offered. |
| TLS cipher hardening | Initial legacy cipher finding corrected; targeted acceptance/rejection retests passed. Full post-fix scanner run not retained. |
| Web security headers | Initial scanner recorded ten missing-header matches; five required headers corrected and retested across response classes. Additional policy hardening remains open. |
| Tenant isolation | 12/12 expected outcomes: three unauthenticated requests rejected, one legitimate request accepted and eight unauthorized cross-scope requests rejected. |
| Authentication and session security | MFA claims recorded; suspended account and role/tenant/permission changes invalidated prior sessions. Owner separately attested browser MFA/dashboard acceptance. |
| Secure SMPP | Synthetic TLS 1.3 authenticated bind, message submission, delivery receipt, acknowledgement and reconnect succeeded. Negative trust/protocol/plaintext cases rejected at the tested secure listener. |
| Peer controls | Approved peer, duplicate/max-bind and slot recovery tests passed; observe mode recorded acceptance/audit, not enforcement. |
| Database and TestLab | Recorded initialization, migration safety, retention, cross-tenant safeguards and concurrent first-use checks passed in disposable QA; exact console/WAL-byte evidence limited. |
| Browser verification | Three browsers passed trusted HTTPS and pre-authentication redirect checks. Automated authenticated dashboard proof is not represented as available. |
| Backup observation | Read-only encrypted repository inventory and archive coverage observed; no new restore in this assessment. |

## Recorded findings
Seven findings were tracked. Five were addressed within the assessed QA scope; one informational policy hardening item and one independent assurance item remain open. The complete 31-row matrix preserves 27 PASS, 3 FAIL and 1 NOT TESTED as originally recorded; two initially failed conditions subsequently passed targeted retests.

## Conclusion
An internal VAPT was conducted on the stated date and scope. This establishes evidence of execution for Control 38, subject to ValueFirst review. It does not demonstrate exhaustive vulnerability coverage, absence of critical/high vulnerabilities, production equivalence or independent certification.

See [test matrix](02_VAPT_Complete_Test_Results.csv), [findings](03_Vulnerability_Findings_and_Retest.md), [evidence manifest](04_SHA256_Evidence_Manifest.txt) and [scope](05_Assessment_Scope_and_Limitations.md).
