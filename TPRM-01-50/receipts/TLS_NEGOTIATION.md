# TLS negotiation — recorded command output excerpts

Source: Only-SMPP, commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, path `docs/compliance/valuefirst-tprm-2026/public-evidence/network-security/TRANSPORT_SECURITY_AND_TLS_VERIFICATION.md`, source Git blob `7e311f3789bac67c7821208f08b2a1fa5a7c835c`. Historical source material, not a new test or auditor approval.

Historical recorded output from web and IAM endpoint checks. Hostnames omitted. Source's legacy TLS failure was a client-side 'no protocols available' error and is not conclusive server-side protocol rejection proof. Native SMPP TLS was reported tested in QA.

### Recorded check 1

```text
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
Protocol  : TLSv1.3
Cipher    : TLS_AES_256_GCM_SHA384
```

### Recorded check 2

```text
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
    Protocol  : TLSv1.2
    Cipher    : ECDHE-ECDSA-AES256-GCM-SHA384
    Verify return code: 0 (ok)
```

### Recorded check 3

```text
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
Protocol  : TLSv1.3
Cipher    : TLS_AES_256_GCM_SHA384
```

### Recorded check 4

```text
807F67ED01000000:error:0A0000BF:SSL routines:tls_setup_handshake:no protocols available:ssl/statem/statem_lib.c:156:
```
