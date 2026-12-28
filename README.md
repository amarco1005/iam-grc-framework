# Enterprise IAM & PKI GRC Framework

A practical, audit-ready **Governance, Risk, and Compliance (GRC)** framework covering hybrid **Identity & Access Management (IAM)**, **Active Directory Tier 0 security**, **Public Key Infrastructure (PKI) / X.509 Certificate Lifecycle Management**, and **security telemetry integration pipelines** (NIST SP 800-53 Rev. 5 aligned, with ISO 27001 & SOC 2 cross-mappings).

## Related Projects & Documentation

- **CLM Automation Console & Runbook (GitHub):** [`amarco1005/cert-lifecycle-management`](https://github.com/amarco1005/cert-lifecycle-management)
- **PKI & Certificate Lifecycle Management (Confluence):** [PKI & Certificate Lifecycle Management — al-techblog.atlassian.net](https://al-techblog.atlassian.net/wiki/spaces/FH/pages/11829250/PKI+Certificate+Lifecycle+Management)
- **Live Certificate Inventory (Confluence):** [Live Certificate Inventory — al-techblog.atlassian.net](https://al-techblog.atlassian.net/wiki/spaces/FH/pages/12156929)

## Repository Contents

- **[`docs/NIST-800-53-Control-Matrix.md`](docs/NIST-800-53-Control-Matrix.md)** — Control validation matrix mapping AD DS, Entra ID, Okta, AD CS/Posh-ACME, and Pentaho/Palo Alto NGFW controls to NIST SP 800-53 Rev. 5, ISO/IEC 27001, and SOC 2 criteria.
- **[`docs/Risk-Register.md`](docs/Risk-Register.md)** — Prioritized risk register covering identity sync drift, unencrypted ETL telemetry, certificate expiration outages, AD attack paths (PingCastle), and API key rotation, with Jira-tracked remediation plans.

## Scope & Architecture Summary

This framework establishes auditable governance across four core domains:

| Domain | Systems in Scope | Primary Identity / Control Plane | Governance Artifacts |
| :--- | :--- | :--- | :--- |
| **Hybrid Identity & SSO/MFA** | Microsoft Entra ID, Okta, Cisco Duo, ADFS | Cloud IdPs + SAML 2.0 / OIDC | Quarterly access reviews (`AC-2`), Conditional Access baselines |
| **Directory Services & Tier 0** | On-premises AD DS, GPO, DNS, Windows Server | Active Directory + PingCastle | Attack-path audits (`RA-5`), LAPS & least-privilege RBAC (`AC-6`) |
| **PKI & Certificate Lifecycle** | AD CS, Posh-ACME, IIS (WinRM), Apache (SSH/SCP) | Central Windows CLM Orchestrator | `cert_inventory.csv`, automated expiration alerts, Confluence sync (`SC-12`) |
| **Security Telemetry Pipelines** | Pentaho Data Integration (PDI), Palo Alto NGFW | Okta SAML/OIDC + AD Kerberos/LDAP | TLS 1.3 enforcement (`SC-8`), IP/zone boundary policy (`SC-7`) |

## Operational Governance Workflow

1. **Discover & Baseline:** Run **PingCastle** assessments against Active Directory, inventory internal/external X.509 certificates via `certutil` and `Posh-ACME`, and catalog identity integrations.
2. **Map Controls:** Align findings and technical controls to **NIST SP 800-53 Rev. 5**, **ISO 27001**, and **SOC 2** Trust Services Criteria.
3. **Track Remediation in Jira Cloud:** Convert identified gaps and attack paths into prioritized Epics/tasks with assigned owners and SLA target dates.
4. **Publish Evidence in Confluence:** Maintain live runbooks, architecture blueprints, and automated certificate inventory tables via REST API (`Invoke-RestMethod`) as an audit-ready single source of truth.

## Security & Portfolio Note

This repository contains **sanitized reference governance documentation** modeled after enterprise lab and architecture work (no production IPs, tenant IDs, API tokens, or private keys).

## Author

**Albert Marco** — IAM & Active Directory Engineer | PKI & PowerShell Automation  
[LinkedIn](https://www.linkedin.com/in/albert-marco)
