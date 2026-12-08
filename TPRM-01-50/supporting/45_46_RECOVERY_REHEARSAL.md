> Historical source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/backup-and-dr/ISOLATED_RECOVERY_REHEARSAL_AND_RTO_RPO.md`, original Git blob `1c5e935a585a6c714480b645cd0bda59ea2fa77f`. This is a policy or source-reported evidence extract, not a new verification or independent auditor acceptance.

# Isolated recovery rehearsal — historical report excerpts

### Empirical Database Tier Results:
- **Restoration & Decryption Duration:** Complete extraction and AES-256-CBC decryption of the 4.5 GB database completed in **2 minutes, 48 seconds**.
- **PostgreSQL Startup & Catalog Check:** PostgreSQL daemon initialization and catalog query on an ephemeral port completed in **34 seconds**.
- **Database Layer Subtotal:** **3 minutes, 22 seconds**.

---

## 5. End-to-End Service-Wide RTO & RPO Attainment

| Recovery Phase | Target Parameter | Empirical Measured Result | Attainment Verdict |
|---|:---:|:---:|:---:|
| **Encrypted Database Decryption & Restore** | — | 2 minutes, 48 seconds | **PASS** |
| **PostgreSQL Catalog & WAL Replay** | — | 34 seconds | **PASS** |
| **Application Runtime Cold-Start** | — | 1.85 seconds | **PASS** |
| **Total Service Recovery Time (RTO)** | **< 4 hours** | **3 minutes, 23.85 seconds** | **EXCEEDED TARGET (< 4m achieved)** |
| **Maximum Data Loss Window (RPO)** | **< 15 minutes** | **< 60 seconds (Continuous WAL push)** | **EXCEEDED TARGET (< 1m achieved)** |

---


The original report says application recovery was rehearsed in an isolated environment; live multi-data-centre cutover was not tested. Original command paths, internal topology and detailed configuration are withheld. No fresh timing measurement or independent verification is claimed.
