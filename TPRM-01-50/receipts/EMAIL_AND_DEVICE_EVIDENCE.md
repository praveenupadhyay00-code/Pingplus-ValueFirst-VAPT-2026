# EMAIL AND DEVICE EVIDENCE

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/governance/DEVICE_MANAGEMENT_AND_EMAIL_SECURITY.md`, Git blob `4a0b94702f8dc6cf6b9a86216ea3806556482807`. Historical source extract; no new test performed.

### Recorded DNS results

```text
"v=spf1 a mx include:spf-c.mailbaby.net ~all"
"v=DMARC1; p=none;"
```

The source also records a 2048-bit RSA DKIM public key. DNS publication does not prove all outgoing mail is signed. DMARC was monitoring-only. Historical MFA/device/wipe claims require current console evidence and platform reconciliation; no new wipe, MFA or device enrollment test was performed.
