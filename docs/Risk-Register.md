# Enterprise IAM & PKI Risk Register

**Reference Entry:** `GRC-2026-88421`  
**Scoring Methodology:** `Risk Score = Likelihood (1–5) × Impact (1–5)`  
- **Critical (20–25)** · **High (12–19)** · **Medium (6–11)** · **Low (1–5)**

| Risk ID | Risk Title & Description | Affected Systems | Linked Control(s) | Inherent Score (L×I) | Mitigation / Remediation Action | Target Residual Score | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-001** | **Identity Sync Mismatch / Orphaned Accounts:** Discrepancies between cloud IdP (Okta/Entra ID) and on-prem AD could leave orphaned or over-privileged local accounts on the Pentaho server. | Okta, Entra ID, AD DS, Pentaho | `AC-2`, `AC-6` | **16 (High)** (4×4) | Enforce quarterly automated reconciliation scripts (PowerShell) comparing cloud identities against on-prem accounts and stale group memberships; remediate exceptions via Jira tickets. | **4 (Low)** (1×4) | Mitigated (Ongoing) |
| **RSK-002** | **Unencrypted ETL / API Telemetry:** Extracting firewall logs or threat telemetry from Palo Alto APIs over HTTP instead of HTTPS could expose sensitive security data in transit. | Pentaho PDI, Palo Alto NGFW | `SC-8`, `SC-7` | **20 (Critical)** (4×5) | Mandate TLS 1.3 for all inbound Palo Alto API queries; whitelist Pentaho host IP in NGFW zone policy and drop unauthorized zone traffic. | **5 (Low)** (1×5) | Mitigated |
| **RSK-003** | **Unplanned SSL/TLS Certificate Expiration:** Missed renewals on internal AD CS or external web certificates cause application outages and user trust failures. | IIS, Apache, Tomcat, AD CS, Let's Encrypt | `SC-12`, `AU-6` | **15 (High)** (3×5) | Operate centralized hub-and-spoke CLM orchestration (Posh-ACME + Cloudflare DNS-01 + WinRM/SSH push), proactive expiration email alerts, and live Confluence inventory tracking. | **3 (Low)** (1×3) | Mitigated |
| **RSK-004** | **Static Service API Keys Without Rotation:** Long-lived API keys used by Pentaho for Palo Alto integration increase blast radius if leaked or compromised. | Palo Alto API, Pentaho, Secrets Vault | `IA-5` | **12 (High)** (3×4) | Automate 90-day API key rotation via privileged secrets management (e.g., CyberArk / encrypted vault) and track cutover milestones as a Jira Epic. | **4 (Low)** (1×4) | Open (Remediation Planned) |
| **RSK-005** | **Missing MFA on On-Premises Server Access:** Direct Kerberos/LDAP administrative access to underlying Linux/Windows hosts without cloud-enforced MFA increases lateral movement risk. | On-Prem Pentaho Linux Host, AD DS | `IA-2`, `AC-6` | **16 (High)** (4×4) | Extend Okta Advanced Server Access (ASA) / MFA enforcement to underlying on-premises server architecture and restrict SSH/RDP to jump hosts. | **4 (Low)** (1×4) | Open (Remediation Planned) |
| **RSK-006** | **Active Directory Attack Paths & Misconfigurations:** Risky delegations, stale privileged accounts, or weak GPO settings discovered in AD assessments could enable privilege escalation. | Active Directory (AD DS), Tier 0 | `RA-5`, `CM-6`, `AC-6` | **15 (High)** (3×5) | Schedule recurring PingCastle assessments, prioritize high-risk findings in Jira Cloud Epics, enforce Windows LAPS, and apply Tier 0 privilege separation. | **4 (Low)** (1×4) | Mitigated (Ongoing) |

## Governance Review Cadence

- **Certificate Inventory & Expiration Alerts:** Automated continuous/daily sync to CSV & Confluence.
- **PingCastle AD Security Assessment:** Quarterly (and after major domain/GPO/trust changes).
- **Cloud-to-On-Prem Identity Reconciliation (`AC-2`):** Quarterly.
- **API Key / Service Account Rotation (`IA-5`):** Every 90 days.
- **Risk Register Executive Review:** Quarterly with Security & Infrastructure stakeholders.
