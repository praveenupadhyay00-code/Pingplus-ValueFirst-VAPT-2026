# FIREWALL BOTH HOSTS

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/NETWORK_FIREWALL_BASELINE.md`, Git blob `4a581c04eeb26abb8ee7fdbce67304b27dd57983`. Historical source extract; no new test performed.

Historical UFW output from the two production hosts. Only default-policy headers and aggregate rule findings are reproduced; private network and peer details omitted.

### Application host

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
```

### Database host

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
```

The source records restricted backend access and default-deny inbound policies. See the source-reported allowlist receipt separately.
