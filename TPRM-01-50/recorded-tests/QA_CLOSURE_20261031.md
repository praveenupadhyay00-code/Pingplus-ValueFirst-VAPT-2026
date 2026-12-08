# QA CLOSURE 20261031

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, `docs/security/valuefirst-final-qa-operational-closure-20261031.md`, blob `50cd9f72ac95a5b227fe2295d6411ca644615443`. Selected recorded results and excerpts, not newly executed tests or standalone raw log files. Private details omitted.

## Closure matrix

| Task | Result | Evidence and disposition |
|---|---|---|
| Live HTTP security headers | **PASS — required set** | `/`, `/api/health`, protected API and authentication/error responses return HSTS, nosniff, DENY framing, strict-origin referrer policy and permissions policy. CSP and five additional Nuclei informational header findings remain open pending workflow-specific policy design. |
| Browser DNS/TLS/branding | **PASS — pre-authentication; owner MFA ceremony pending** | macOS validates the approved QA CA. Chrome 156, Brave 155 and Safari 27 reached `https://edge` with normal certificate verification, loaded the Ping Pulse title/logo/favicon, returned live API health and reached the Keycloak realm with `acr_values=urn:pingpulse:mfa`. Sanitized evidence is frozen. An authenticated administrator dashboard screenshot remains pending the owner's personal credential, OTP and review ceremony; no credential or OTP was fabricated or extracted. |
| SMPP TLS | **PASS — isolated synthetic QA** | Actual listener is `app:2778`, not 2776. TLS 1.3/AES-128-GCM, private-CA validation, authenticated synthetic bind, submit_sm/DLR, disconnect/reconnect, invalid-CA rejection, TLS 1.1 rejection and plaintext rejection passed. No live peer was contacted. |
| CBC disposition | **PASS — web QA remediated** | QA Nginx restricts TLS 1.2 to ECDHE AES-GCM/ChaCha20. Tested `ECDHE-RSA-AES256-GCM-SHA384` succeeds; `AES256-SHA` and `ECDHE-RSA-AES256-SHA` fail. No exception was signed. Go SMPP TLS negotiated TLS 1.3 AEAD; no CBC requirement was demonstrated. |
| Internal VAPT reconciliation | **PASS — report corrected** | Broad 100% claims narrowed, web/SMPP evidence separated, source SHA/environment recorded, raw hashes retained, untested browser trust and additional header policies explicit. Owner signature remains pending. |
| Targeted qualification | **PASS with owner sign-off gate** | Existing qualified test evidence was retained without rerunning completed phases. This focused unit proved maintained edge configuration persistence and pre-authentication browser acceptance. Authenticated owner dashboard/MFA completion remains a human sign-off step. |

| Browser | Version | Certificate/branding/API/MFA result | Authenticated dashboard |
|---|---:|---|---|
| Chrome | 156.0.8078.74 | **PASS** — native verification, title/logo/favicon, health 200, Keycloak MFA redirect | **PENDING OWNER CEREMONY** |
| Brave | [address/version omitted] | **PASS** — native verification, title/logo/favicon, health 200, Keycloak MFA redirect | **PENDING OWNER CEREMONY** |
| Safari | 27.0.1 | **PASS** — `IsSecure=true`, title/favicon/logo, health JSON, Keycloak MFA redirect | **PENDING OWNER CEREMONY** |

Original raw files are referenced by hashes, not stored in this repository.
