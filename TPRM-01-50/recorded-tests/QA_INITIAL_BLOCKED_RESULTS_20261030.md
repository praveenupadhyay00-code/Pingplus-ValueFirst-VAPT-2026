# QA INITIAL BLOCKED RESULTS 20261030

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, `docs/security/valuefirst-p0-isolated-operational-acceptance-20261030.md`, blob `11f47986d1e0dd4af45074326ee278ee92891571`. Selected recorded results and excerpts, not newly executed tests or standalone raw log files. Private details omitted.

## Verdict

**Overall: BLOCKED.** The isolated gateway and Keycloak MFA positive path produced useful PASS evidence and exposed one genuine JWT permission regression. The correction is source-qualified locally. Docker Desktop then developed content-store I/O corruption, preventing a corrected API container, further container execution, SMPP submit/DLR/reconnect proof, TestLab storage inspection and the ASR browser run. No production system was contacted or changed.

The final recovery preflight on 2026-10-30 remained **BLOCKED** before any operational rerun. The only configured Docker context was the shared Docker Desktop runtime, the host data volume was 99% used with 7.7 GiB available, unrelated containers were present, the acceptance API container remained dead with a containerd metadata `input/output error`, and read-only image accounting and PostgreSQL log access reproduced content-store I/O errors. The recovered QA remnants also exposed PostgreSQL, Redis and NATS on loopback host ports, so they did not satisfy the required zero-published-port seal. No container was started, stopped, removed or modified during this recovery preflight.

This report does not formally accept ValueFirst TPRM controls.

### 4. SMPP TLS end-to-end - BLOCKED


Operational handshake, bad-CA, submit_sm, submit_sm_resp, synthetic DLR and reconnect attempts could not run after every `docker exec` began returning `input/output error`. No real SMS, upstream route or supplier connection existed. Plaintext behavior was not changed.

### 5. Bind allowlist - BLOCKED after source-level PASS

Source-level real-bind tests passed for observe acceptance, enforce rejection, matching CIDR acceptance, duplicate supplier system-ID rejection and tenant/supplier-scoped policy lookup. The operational container path was blocked before independent customer/supplier binds and reconnect could be completed.


### 6. TestLab retention - BLOCKED

- `TestOTPAndDestinationEvidenceMasking` passed: keyed verifier and masked evidence behavior remain source-qualified.
- Only synthetic OTP/message configuration was used and staging TestLab bootstrap was disabled.
- Runtime database row/cleanup inspection was blocked by Docker I/O failure.
- No automatic MT cleanup exists at the qualified source.
- Owner-approval draft: `docs/security/valuefirst-testlab-retention-policy-draft.md`.

Initial failures retained; see later qualification and VAPT matrix for subsequent retests.
