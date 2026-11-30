# Assessment scope and limitations

## Included
Isolated synthetic QA network and selected web, API, authentication, messaging transport, tenant authorization, database and browser workflows; one separate read-only backup inventory observation.

## Excluded
Active production penetration testing, real customer or supplier traffic, external counterparty systems, destructive testing, volumetric denial-of-service, social engineering, wireless, endpoint/mobile testing, exhaustive application/API coverage and source-wide security analysis.

## Evidence limitations
- Exact original Nmap, Nuclei and testssl.sh commands and numeric exit codes were not retained in their recorded artifacts.
- Original Nuclei template-set coverage was not sufficiently preserved for an exhaustive claim.
- testssl.sh version was recorded in inventory, not embedded in its output.
- Some disposable database tests lack separately retained exact console and WAL-byte receipts.
- Browser automation was pre-authentication; authenticated dashboard acceptance was separately owner-attested.
- Raw scan receipts are referenced by historical hashes but not included in this public repository.
- Independent assessment and independent retest were not established.
- QA test results must not be treated as production deployment or verification evidence.
- No signature or ValueFirst approval is asserted.

This publication is limited to Control 38 and retains the source outcomes while omitting sensitive infrastructure identifiers, source paths, credentials, customer information and detailed reproduction instructions. It is not an independent VAPT certificate.
