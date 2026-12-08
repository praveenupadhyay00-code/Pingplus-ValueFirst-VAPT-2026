# PASSWORD AND REVOCATION EVIDENCE

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/identity-access/PASSWORD_POLICY_AND_REVOCATION_CONTROLS.md`, Git blob `79ff940ded81c0ccc0c2dc9f8e4660387b0494f7`. Historical source extract; no new test performed.

### A. Password Hardening & Brute Force Protection (Control 9)
- **IAM Complexity:** Keycloak password policies enforce minimum length (12 characters), mixed-case, digits, and special characters for all administrative accounts.
- **Brute Force Lockout:** Keycloak attack detection is active. Excessive failed authentication attempts (`numFailures >= 8`) automatically place the user account into `user_temporarily_disabled` status, mitigating automated credential-stuffing attacks.
- **Scope Note on 90-Day Rotation:** The system owner enforces 90-day password rotation for administrative staff. However, because automated global forced expiry across all historical SMPP binds is not implemented (as uncoordinated bind password changes break carrier traffic), Control 9 is classified as **PARTIALLY EVIDENCED**.


The source reports default OS credentials disabled and unique administrative credentials. Account names and credential paths omitted.

### C. Immediate Session & Credential Revocation (Control 14)
- **Token Invalidation:** Application JWT middleware  performs database-backed status validation. When an administrator or user is flagged inactive (`is_active = false`), subsequent API calls immediately return `401 Unauthorized` without waiting for token expiry.
- **Keycloak SSO Session Termination:** Invoking session logout via Keycloak OIDC immediately terminates the user's active session across all connected applications.
- **Verification:** Unit and integration test suites (`TestAdminRevocation_DisabledUser`, `TestSessionTermination`) confirm that disabled credentials cannot access protected routes.

No new Keycloak screenshot or global 90-day expiry verification is included.
