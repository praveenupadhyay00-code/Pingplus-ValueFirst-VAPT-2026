> Historical source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/policies/BUSINESS_CONTINUITY_POLICY_SUMMARY.md`, original Git blob `5edde74809c167b6726b5130367807cba5b6c24b`. This is a policy or source-reported evidence extract, not a new verification or independent auditor acceptance.

# Business Continuity & Disaster Recovery Policy Summary

**Document ID:** `PP-POL-BCP-2026-V1`  
**Effective Date:** 11 April 2026  
**Status:** Approved and in effect  
**Applicability:** Core telecom routing, customer API, message processing, and billing databases.  

---

## 1. Objectives & Recovery Metrics
Pingplus Media designs its core messaging infrastructure for high availability and resilient disaster recovery:
- **Recovery Time Objective (RTO):** Target of less than **4 hours** for full database and routing service reconstitution following a major catastrophic facility outage.
- **Recovery Point Objective (RPO):** Target of less than **15 minutes** for data durability, enabled by continuous PostgreSQL Write-Ahead Log (WAL) archiving.

## Backup architecture (summary)
The source policy describes local and encrypted remote backup tiers, daily differential backups and continuous WAL archiving. Isolated restoration rehearsals are specified. Exact backup schedules and private architecture details are withheld.

Public policy: https://pingplusmedia.com/business-continuity/
