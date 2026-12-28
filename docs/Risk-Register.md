# Enterprise IAM, Active Directory Lab & PKI Risk Register

**Reference Entries:** `[GRC-01]` (Active Directory Lab) · `GRC-2026-88421` (Hybrid IAM, PKI & Telemetry Pipeline)  
**Scoring Methodology:** `Risk Score = Likelihood (1–5) × Impact (1–5)`  
- **Critical (20–25)** · **High (12–19)** · **Medium (6–11)** · **Low (1–5)**  
*(Note: `[GRC-01]` retains its native `12 - Medium` severity label for `RSK-AD-001` as exported from Confluence.)*

## 1. Active Directory Lab Risk Register (`[GRC-01]` — `al-techblog.com`)

| Risk ID | Vulnerability / Finding | Linked Control(s) | Inherent Likelihood | Inherent Impact | Risk Score | Mitigation Control | Remediation Status | Jira Ticket Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-AD-001** | **Active Directory ESC1** (AD CS misconfigured certificate template) | `SC-12`, `AC-6` | 3 - Likely | 4 - Major | **12 - Medium** | Restrict misconfigured certificate template and remove `Enroll` permissions for `Domain Users`. | **In progress** | *(Pending Jira ID)* |
| **RSK-AD-002** | **Privileged Accounts — Admin Control & Control Paths** (PingCastle Category Score: `50 / 100`) | `AC-6`, `RA-5` | 3 - Likely | 5 - Critical | **15 - High** | Audit explicit permission overrides and indirect escalation paths to Domain Admin; enforce Tier 0 separation and least privilege. | Open | *(Pending Jira ID)* |
| **RSK-AD-003** | **Stale Objects — Inactive Users & Computers** (PingCastle Category Score: `31 / 100`) | `AC-2`, `CM-6` | 4 - Likely | 3 - Moderate | **12 - Medium** | Automate stale account discovery, disablement, and OU quarantine using PowerShell hygiene scripts. | Open | *(Pending Jira ID)* |
| **RSK-AD-004** | **Anomalies — Backup Policy Isolation** (PingCastle Aggregated) | `SC-7`, `AC-6` | 2 - Unlikely | 4 - Major | **8 - Medium** | Review backup share ACLs and isolate system backup paths to dedicated Tier 0 / backup operator principals. | Open | *(Pending Jira ID)* |

## 2. Hybrid IAM, PKI & Telemetry Pipeline Risks (`GRC-2026-88421`)

| Risk ID | Risk Title & Description | Affected Systems | Linked Control(s) | Inherent Score (L×I) | Mitigation / Remediation Action | Target Residual Score | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSK-001** | **Identity Sync Mismatch / Orphaned Accounts:** Discrepancies between cloud IdP (Okta/Entra ID) and on-prem AD could leave orphaned or over-privileged local accounts on the Pentaho server. | Okta, Entra ID, AD DS, Pentaho | `AC-2`, `AC-6` | **16 (High)** (4×4) | Enforce quarterly automated reconciliation scripts (PowerShell) comparing cloud identities against on-prem accounts and stale group memberships; remediate exceptions via Jira tickets. | **4 (Low)** (1×4) | Mitigated (Ongoing) |
| **RSK-002** | **Unencrypted ETL / API Telemetry:** Extracting firewall logs or threat telemetry from Palo Alto APIs over HTTP instead of HTTPS could expose sensitive security data in transit. | Pentaho PDI, Palo Alto NGFW | `SC-8`, `SC-7` | **20 (Critical)** (4×5) | Mandate TLS 1.3 for all inbound Palo Alto API queries; whitelist Pentaho host IP in NGFW zone policy and drop unauthorized zone traffic. | **5 (Low)** (1×5) | Mitigated |
| **RSK-003** | **Unplanned SSL/TLS Certificate Expiration:** Missed renewals on internal AD CS or external web certificates cause application outages and user trust failures. | IIS, Apache, Tomcat, AD CS, Let's Encrypt | `SC-12`, `AU-6` | **15 (High)** (3×5) | Operate centralized hub-and-spoke CLM orchestration (Posh-ACME + Cloudflare DNS-01 + WinRM/SSH push), proactive expiration email alerts, and live Confluence inventory tracking. | **3 (Low)** (1×3) | Mitigated |
| **RSK-004** | **Static Service API Keys Without Rotation:** Long-lived API keys used by Pentaho for Palo Alto integration increase blast radius if leaked or compromised. | Palo Alto API, Pentaho, Secrets Vault | `IA-5` | **12 (High)** (3×4) | Automate 90-day API key rotation via privileged secrets management (e.g., CyberArk / encrypted vault) and track cutover milestones as a Jira Epic. | **4 (Low)** (1×4) | Open (Remediation Planned) |
| **RSK-005** | **Missing MFA on On-Premises Server Access:** Direct Kerberos/LDAP administrative access to underlying Linux/Windows hosts without cloud-enforced MFA increases lateral movement risk. | On-Prem Pentaho Linux Host, AD DS | `IA-2`, `AC-6` | **16 (High)** (4×4) | Extend Okta Advanced Server Access (ASA) / MFA enforcement to underlying on-premises server architecture and restrict SSH/RDP to jump hosts. | **4 (Low)** (1×4) | Open (Remediation Planned) |

## Governance Review Cadence

- **Certificate Inventory & Expiration Alerts:** Automated continuous/daily sync to CSV & Confluence.
- **PingCastle AD Security Assessment:** Quarterly (and after major domain/GPO/trust changes).
- **Cloud-to-On-Prem Identity Reconciliation (`AC-2`):** Quarterly.
- **API Key / Service Account Rotation (`IA-5`):** Every 90 days.
- **Risk Register Executive Review:** Quarterly with Security & Infrastructure stakeholders.
