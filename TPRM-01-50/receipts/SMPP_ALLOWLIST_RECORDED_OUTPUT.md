# SMPP ALLOWLIST RECORDED OUTPUT

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/SMPP_PORT_2775_ALLOWLIST_VERIFICATION.md`, Git blob `b668f18df8c164eb2801ce2e415d61c1a2118c23`. Historical source extract; no new test performed.

### Recorded firewall policy

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip```

### Recorded rules (peer addresses removed)

```text
[ 5] 2775/tcp                   ALLOW IN    [APPROVED PEER REDACTED]
[ 6] 2775/tcp                   ALLOW IN    [APPROVED PEER REDACTED]
[ 7] 2775/tcp                   ALLOW IN    [APPROVED PEER REDACTED]```

The source reports three restricted rules and one observed matching established connection. Raw socket addresses omitted. This is historical firewall evidence, not a proof that application observe mode enforces rejection or that all SMPP transport is encrypted.
