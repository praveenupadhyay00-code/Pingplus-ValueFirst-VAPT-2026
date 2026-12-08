# QA OPERATIONAL ACCEPTANCE 20261031

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, `docs/security/valuefirst-p0-final-post-hardening-qualification.md`, blob `43b46a8fd94dbf28908d6dbea92d0adf9d3a9fa7`. Selected recorded results and excerpts, not newly executed tests or standalone raw log files. Private details omitted.

| Gate | Scope | Status | Result Summary |
|---|---|---|---|
| **3. SMPP TLS End-to-End** | Network / Protocol | **PASS** | Sealed container TLS 1.3 handshake, authenticated bind, submit_sm, deliver_sm DLR receipt, deliver_sm_resp ACK, unbind/reconnect. Insecure TLS 1.1, untrusted CA, and plaintext connections rejected. (`TestSMPPTLSOperationalE2E_LiveContainer` PASS 0.095s). |
| **4. Peer IP Allowlist** | Network / Security | **PASS** | CIDR matching verified; approved CIDR accepted; unapproved CIDR under observe mode accepted and audit logged without packet drop; duplicate bind rejected (status 0x05); slot released on disconnect. (`TestPeerAllowlistOperationalE2E_LiveContainer` PASS 0.356s). |
| **6. Build Tag Isolation** | Security Gate | **PASS** | Untagged `go test` excludes all 3 isolated QA tests (0 matched); `-tags isolatedqa` compiles and runs them. |
| **7. Go Unit & Integration** | Backend Regression | **PASS** | `internal/network` (2.49s), `internal/session` (0.41s), `internal/db` (1.78s) all PASS. |
| **8. Go Race Detector** | Concurrency Safety | **PASS** | `go test -race ./internal/network/... ./internal/session/...` PASS (11.8s / 3.39s) with 0 data races. |
| **9. Go Vet & Server Build** | Toolchain Hygiene | **PASS** | `go vet ./...` PASS (0 warnings); `go build ./cmd/server` PASS. |
| **10. Frontend Tests & Build** | UI Regression | **PASS** | Vitest: 52/52 tests PASS (11 test files); UTC formatters: 123 files scanned, 0 violations; Vite production bundle built in 9.03s; npm audit: 0 high/critical. |
| **11. ASR Live Browser Acceptance** | Full Stack Proof | **PASS** | Headless Chromium execution against HTTPS edge; 10 synthetic messages (8 DELIVRD, 2 UNDELIV); ASR observed = 80.00%, expected = 80.00% (diff 0.00%); modal breakdown rows = 1; screenshots captured. PASS (3.1s). |

---

### 4.1 TLS Operational Test (`TestSMPPTLSOperationalE2E_LiveContainer`)
- **Protocol**: TLS 1.3 (Cipher: `TLS_AES_128_GCM_SHA256`)
- **Bind Authentication**: Accepted (synthetic account)
- **Submit SM**: Accepted
- **Deliver SM (DLR)**: Received synthetically within 32ms; `deliver_sm_resp` ACK sent.
- **Unbind / Disconnect**: Clean session termination.
- **Negative Controls**:
  - Untrusted CA rejected with `certificate signed by unknown authority`.
  - Legacy TLS 1.1 handshake rejected with `protocol version not supported`.
  - Plaintext TCP connect to TLS listener rejected.
- **Duration**: 0.095s. **VERDICT**: **PASS**.

### 4.2 Peer Allowlist Operational Test (`TestPeerAllowlistOperationalE2E_LiveContainer`)
- **Mode**: `observe` (configured via `SMPP_BIND_IP_ALLOWLIST_MODE=observe`)
- **Approved CIDR**: Bind accepted immediately.
- **Unapproved Peer IP**: Bind accepted under observe mode without packet drop; audit warning recorded in `user_activity_logs`.
- **Concurrent Bind Limit**: Duplicate bind attempt rejected with status `0x05` (`ESME_RALYBND`).
- **Slot Release**: Re-acquired cleanly after initial session disconnect.
- **Duration**: 0.356s. **VERDICT**: **PASS**.

---

### 3.2 In-Memory Revocation Matrix Results
1. **Baseline Active Account**: HTTP 200 OK — Authorized access accepted.
2. **Account Suspension**: HTTP 401 Unauthorized (`{"error":"admin_session_revoked"}`) — Suspended account denied immediately.
3. **Account Restoration**: HTTP 200 OK — Restored account access re-authorized.
4. **Role Mutation**: HTTP 401 Unauthorized (`{"error":"admin_session_role_changed"}`) — Invalidation immediate.
5. **Tenant Mutation**: HTTP 401 Unauthorized (`{"error":"admin_session_revoked"}`) — Mismatch rejected.
6. **Permissions Mutation**: HTTP 401 Unauthorized (`{"error":"admin_session_permissions_changed"}`) — Invalidation immediate.
7. **Restored Baseline**: HTTP 200 OK — System returned to consistent state.
8. **Token Cleanup**: Unset from shell memory; zero tokens written to persistent storage.

---

The source also records a PASS for disposable Timescale migration safety and credential hygiene. Private runner locations, identities, guard markers and credential details omitted. Release approval was pending.
