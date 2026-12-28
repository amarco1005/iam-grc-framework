# Active Directory Security Baseline Audit Log

**Target Domain:** `al-techblog.com` (Lab Environment)  
**Audit Date:** November 4, 2026  
**Assessment Tool:** PingCastle (Standalone Healthcheck)  
**Initial Domain Risk Score:** **50 / 100**  

---

## Identified Risk Vectors & Findings Matrix

| Pillar Component | Category Score | Key Matched Rules / Vulnerabilities | Target Impact |
| :--- | :--- | :--- | :--- |
| **Privileged Accounts** | **50 / 100** | Admin Control, Control Paths | High risk of configuration manipulation or indirect path privilege escalation |
| **Stale Objects** | **31 / 100** | Inactive Users / Computers | Outdated infrastructure footprint expanding baseline entry vulnerabilities |
| **Anomalies** | **Aggregated** | Backup Policy Isolation | Potential exposure or unhardened access paths to data repositories |
| **AD CS / PKI Templates** | *Supplemented via `[GRC-01]`* | Active Directory **ESC1** (`RSK-AD-001`) | Potential privilege escalation via misconfigured certificate template enrollment permissions |

---

## Documented Audit Data Capture & Remediation Checklist

*Use this section to log raw counts and sanitized extracts from PingCastle expanded category reports after each assessment cycle.*

### 1. Privileged Accounts Detail Tracking (`Admin Control` & `Control Paths`)
- **Admin Control Metrics:** `[Log specific privileged groups or explicit account permission overrides flagged in PingCastle]`
- **Control Paths Metrics:** `[Log any indirect/unmonitored paths allowing standard domain assets to elevate to Domain Admin]`
- **Linked Remediation:** Track remediation as Jira Cloud Epics; enforce Tier 0 separation and least-privilege RBAC (`AC-6`, `RA-5`).

### 2. Stale Objects Detail Tracking (`Inactive Users / Computers`)
- **Inactive Objects:** `[Log counts of stale computer accounts and inactive user accounts exceeding rotation/inactivity thresholds]`
- **Linked Remediation:** Run scheduled PowerShell cleanup/disablement scripts (`AC-2`) and re-verify score reduction on the next PingCastle scan.

### 3. Backup Configuration (`Backup Policy Isolation`)
- **Access Rules:** `[Log backup share locations, directory ACL strings, or security principals holding access to system backups]`
- **Linked Remediation:** Isolate backup targets from Domain User read/modify access and restrict administrative control to dedicated backup principals (`SC-7`, `AC-6`).

### 4. AD CS Certificate Template Hardening (`ESC1` — `RSK-AD-001`)
- **Finding:** Misconfigured certificate template permitting enrollment by `Domain Users`.
- **Mitigation:** Restrict template permissions, remove `Enroll` permissions for `Domain Users`, and require Manager Approval / authorized enrollment agents (`SC-12`, `AC-6`).
- **Status:** In progress — see [`docs/Risk-Register.md`](Risk-Register.md).
