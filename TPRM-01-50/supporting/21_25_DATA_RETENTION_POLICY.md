> Historical source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/policies/DATA_RETENTION_POLICY_SUMMARY.md`, original Git blob `c418755713357406c3df0d374d26729ae18683ec`. This is a policy or source-reported evidence extract, not a new verification or independent auditor acceptance.

# Data Retention & Privacy Deletion Policy Summary

**Document ID:** `PP-POL-RET-2026-V1`  
**Effective Date:** 11 April 2026  
**Status:** Approved and in effect  
**Applicability:** Customer CDRs, message logs, billing records, and audit events.  

---

## 1. Retention Durations
In alignment with enterprise telecom compliance, regulatory obligations, and customer reconciliation requirements:
- **Call Detail Records (CDRs) & Delivery Logs:** Retained for exactly **180 days** to support billing auditability, carrier reconciliation, and regulatory dispute resolution.
- **Message Content & Body Text:** Scrubbed or pseudonymized per customer tenant privacy configurations, retaining cryptographic hashes for integrity proof.
- **Security & Activity Logs:** Retained for **365 days** across SIEM and system journals for forensic analysis.
- **Automated Expired Data Purge:** Automated background retention workers cycle expired records past their mandatory retention window.

*Full public text available at: https://pingplusmedia.com/data-retention/*
