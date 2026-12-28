# NIST SP 800-53 Rev. 5 Control Validation Matrix

**Reference Entry:** `GRC-2026-88421` (Hybrid IAM, PKI & Telemetry Pipeline Governance)  
**Status:** Complete — Ready for Portfolio & Audit Review  
**Last Updated:** December 28, 2026  

## 1. Identity & Access Architecture Mapping

To maintain a Zero Trust posture, interactive administrative access across cloud and on-premises platforms is gated by centralized Identity Providers (IdPs):

| System / Platform | Authentication Mechanism | Primary Identity Provider | Role / Group Mapping |
| :--- | :--- | :--- | :--- |
| **Pentaho User Console (PDI)** | SAML 2.0 | Okta (Cloud IdP) | Provisioned via Okta groups (e.g., `SRE-Data-Engineers`) |
| **Palo Alto NGFW Admin** | OpenID Connect (OIDC) | Okta (Cloud IdP) | Tier-1 & Tier-2 Network Security Operations |
| **On-Prem Pentaho Host Server** | Kerberos / LDAP | Active Directory (On-Prem) | Local system admins & dedicated service accounts |
| **Windows / Cloud Workloads** | SAML 2.0 / OIDC / Kerberos | Entra ID + AD DS | RBAC security groups, Conditional Access, PIM |
| **CLM Orchestrator Console** | Windows Auth + Encrypted Token | AD DS + DPAPI (`confluence_token.enc`) | PKI / Infrastructure Administrators |

## 2. Control Validation Matrix

| Control ID (NIST 800-53) | Cross-Map (ISO 27001 / SOC 2) | Domain / System | Control Requirement | Validation Evidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AC-2** (Account Management) | A.9.2 / CC6.1, CC6.2 | Okta, Entra ID & On-Prem AD | Automated provisioning/deprovisioning and quarterly identity reconciliation to eliminate orphaned accounts. | Quarterly reconciliation scripts auditing cloud IdP vs. on-prem AD identities and stale accounts via PowerShell. | Pass (Automated Review) |
| **AC-6** (Least Privilege) | A.9.2.3 / CC6.3 | AD DS, Tier 0, Linux/Windows | Enforce RBAC, separate Tier 0 admin accounts, and restrict Linux deployment reload permissions. | Dedicated `certdeploy` account scoped strictly to `NOPASSWD: /bin/systemctl reload apache2`; RBAC groups mapped in Okta/AD. | Pass |
| **IA-2** (Identification & Authentication) | A.9.4.2 / CC6.1 | Pentaho Platform & Admin Interfaces | Centralized MFA/SSO authentication; disable local standalone admin databases where supported. | Local Pentaho user DB disabled; all admin/viewer authorizations brokered through Okta SSO with MFA policy. | Pass |
| **IA-5** (Authenticator Management) | A.9.4.3 / CC6.1 | Palo Alto API Keys & Confluence Tokens | Encrypt stored API tokens and enforce scheduled rotation (90-day target for service API keys). | Confluence token stored encrypted locally (`confluence_token.enc`); CyberArk/automated 90-day API key rotation tracked in Jira. | In Progress (Remediation Open) |
| **SC-7** (Boundary Protection) | A.13.1 / CC6.6 | Palo Alto Networks NGFW | Restrict ETL and management traffic to explicitly whitelisted zones/hosts; drop unauthorized traffic. | Pentaho server IP explicitly whitelisted in Palo Alto zone security policies; unauthorized zone traffic dropped by rule. | Pass |
| **SC-8** (Transmission Confidentiality) | A.14.1.2 / CC6.7 | Pentaho ↔ Palo Alto API & Web Hosts | Mandate encrypted transport (TLS 1.2/1.3) for all API telemetry extraction and web endpoints. | Palo Alto API enforcement mandates HTTPS/TLS 1.3; automated X.509 SSL/TLS bindings pushed to IIS and Apache. | Pass |
| **SC-12** (Cryptographic Key Establishment & Management) | A.10.1.2 / CC6.7 | AD CS, Posh-ACME, OpenSSL / Keytool | Centralize X.509 certificate lifecycle tracking, automated renewal, chain validation, and revocation monitoring. | Hub-and-spoke CLM console (`Start-CertDashboardGUI.ps1`), `cert_inventory.csv` ledger, and live Confluence inventory dashboard. | Pass |
| **CM-6** (Configuration Settings) | A.12.6 / CC7.1 | Windows Server & AD DS | Apply hardened baselines via GPO and maintain documented runbooks for repeatable deployments. | Standardized GPO baselines, documented v3 CLM Runbook, and Confluence architecture blueprints. | Pass |
| **AU-6** (Audit Review, Analysis & Reporting) | A.12.4 / CC7.2 | Splunk SIEM, HTML & Confluence | Continuously monitor authentication anomalies and publish audit-ready compliance inventories. | HTML compliance dashboards, proactive expiration alerting, and automated Confluence REST API inventory sync. | Pass |
| **RA-5** (Vulnerability Monitoring & Scanning) | A.12.6.1 / CC7.1 | Active Directory & Hosts | Run recurring identity posture and vulnerability assessments; track findings to closure. | PingCastle AD health/attack-path reports converted into prioritized Jira Cloud remediation Epics. | Pass |

## 3. Compliance Framework Alignment Notes

- **NIST SP 800-53 Rev. 5:** Primary baseline control taxonomy used above.
- **ISO/IEC 27001:** Control cross-references aligned to Annex A access control, cryptography, operations, and communications domains.
- **SOC 2 Type II:** Mapped to Common Criteria (`CC6` Logical & Physical Access, `CC7` System Operations).
