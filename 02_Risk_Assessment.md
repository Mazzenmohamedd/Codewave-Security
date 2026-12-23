# 02 - Risk Assessment
### Threat & Risk Analyst | Phase: Risk Analysis

> Based on the Assets table produced by Person 1 (see `01_Organization_Profile.md`)
> Risk scoring in this document follows the **CVSS v3.1 (Common Vulnerability Scoring System)** methodology.

---

## 1. Asset Coverage Cross-Check

Before analyzing threats, every asset listed in Person 1's Asset Inventory is mapped here to confirm full coverage — no asset is left unassessed.

| Department | Asset (from Person 1) | Covered by Threat ID |
|---|---|---|
| HR | Employee PCs | T1, T2 |
| HR | Employee Personal Records | T1, T6 |
| HR | HR Management System | T3, T9 |
| HR | Recruitment Files | T6, T9 |
| Development | Developer PCs | T1, T2, T6 |
| Development | Source Code Repositories | T3, T9 |
| Development | Dev/Test Servers | T6, T8 |
| Development | Client Project Codebases | T3, T9 |
| Development | API Keys / Service Credentials | T4, T9 |
| UI/UX | Design PCs | T1, T2, T6 |
| UI/UX | Design Files | T3, T9 |
| UI/UX | Client Branding Assets | T3, T9 |
| UI/UX | Design Software Licenses | T6 |
| Finance | Finance PCs | T1, T2, T6 |
| Finance | Financial Records & Accounting System | T3, T9 |
| Finance | Client Billing & Payment Database | **T5 (SQL Injection)**, T3 |
| Finance | Bank / Payment Gateway Credentials | T1, T4 |
| IT & Security | Domain Controller | T7, T4 |
| IT & Security | Network Infrastructure | T8 |
| IT & Security | Administrator Credentials | T1, T4, T7 |
| IT & Security | Monitoring / Logging Systems | T9 |
| IT & Security | Backup Systems | T6 |

✅ **Result:** All assets identified by Person 1 have at least one corresponding threat scenario below.

---

## 2. Threat Catalog (Threat IDs)

| ID | Threat | Primary Target |
|---|---|---|
| T1 | Phishing Attack | Employee credentials (all departments) |
| T2 | Weak Password Attack (Brute Force) | Employee accounts / workstations |
| T3 | Unauthorized Access (Misconfigured Permissions) | Shared folders, source code, design files, financial records |
| T4 | Credential Theft / Privilege Escalation | Admin & service credentials |
| T5 | SQL Injection | Web application connected to the Client Billing Database |
| T6 | Malware / Ransomware | All workstations, servers, backups |
| T7 | Domain Controller Compromise | Active Directory infrastructure |
| T8 | Network Sniffing / Man-in-the-Middle | Network infrastructure |
| T9 | Insider Threat | Source code, financial data, client data, credentials |

---

## 3. CVSS-Based Risk Scoring

CVSS v3.1 base scores range from **0.0 to 10.0** and map to the following severity levels:

| CVSS Score | Severity |
|---|---|
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

| ID | Threat | Attack Vector | Attack Complexity | Privileges Required | User Interaction | CVSS Base Score | Severity |
|---|---|---|---|---|---|---|---|
| T1 | Phishing Attack | Network | Low | None | Required | 8.1 | High |
| T2 | Weak Password Attack | Network | Low | None | None | 8.8 | High |
| T3 | Unauthorized Access (Misconfig. Permissions) | Network | Low | Low | None | 8.2 | High |
| T4 | Credential Theft / Privilege Escalation | Network | Low | Low | None | 8.8 | High |
| T5 | SQL Injection | Network | Low | None | None | **9.8** | **Critical** |
| T6 | Malware / Ransomware | Network | Low | None | Required | 8.6 | High |
| T7 | Domain Controller Compromise | Network | High | High | None | 8.4 | High |
| T8 | Network Sniffing / MITM | Adjacent Network | High | None | None | 5.9 | Medium |
| T9 | Insider Threat | Local | Low | Low | None | 7.7 | High |

> **Note:** Scores reflect worst-case base metrics assuming no mitigation is in place. These scores will be re-evaluated after Active Directory and Group Policy controls are applied (Person 5), to demonstrate measurable risk reduction in the Before/After comparison (Person 6).

---

## 4. Threat Details & Impact

| ID | Threat | Target | Impact |
|---|---|---|---|
| T1 | Phishing Attack | Employee login credentials | Credential theft leading to unauthorized system access |
| T2 | Weak Password Attack | Employee accounts | Device compromise and access to local/shared files |
| T3 | Unauthorized Access | Source code, design files, financial records (via shared folders) | Data leakage, tampering, breach of client confidentiality |
| T4 | Credential Theft / Privilege Escalation | Admin credentials | Full compromise of infrastructure and all departments |
| T5 | SQL Injection | **The web application layer that connects to and queries the Client Billing Database** — not the database engine directly | Theft or manipulation of client payment data, potential full database dump, legal and financial liability |
| T6 | Malware / Ransomware | All workstations, servers, backups | File encryption/loss, business downtime |
| T7 | Domain Controller Compromise | Active Directory / Domain Controller | Full control over network, accounts, and permissions |
| T8 | Network Sniffing / MITM | Data in transit between departments | Interception of credentials and sensitive data |
| T9 | Insider Threat | Any critical asset (source code, financial data, client data) | Intentional or negligent data leakage, sabotage, or fraud by an authorized user |

**On SQL Injection specifically:** the Client Billing Database itself is never directly exposed to end users. The actual attack surface is the **front-end/back-end web application** that accepts user input (e.g., search fields, login forms, billing forms) and passes it to SQL queries without proper sanitization. This is why mitigation targets the **application layer** (input validation, parameterized queries) rather than the database server configuration alone.

**On Insider Threat specifically:** unlike external attacks, this threat originates from a **legitimate, authorized user** (employee, contractor) misusing their existing access — whether intentionally (data theft, sabotage, fraud) or negligently (mishandling sensitive files). It cannot be fully prevented by perimeter security alone and requires internal controls (least privilege, monitoring, auditing).

---

## 5. Mitigation Strategies

| ID | Threat | Mitigation Strategy |
|---|---|---|
| T1 | Phishing Attack | Security awareness training, email filtering, multi-factor authentication (MFA) |
| T2 | Weak Password Attack | Strong Password Policy + Account Lockout Policy enforced via GPO |
| T3 | Unauthorized Access | Active Directory with OUs, NTFS/Share permissions aligned to least privilege, regular access reviews |
| T4 | Credential Theft / Privilege Escalation | Tiered admin model, MFA for privileged accounts, restrict use of Domain Admin accounts |
| **T5** | **SQL Injection** | Input validation and sanitization, parameterized queries / prepared statements, Web Application Firewall (WAF), least-privilege database service accounts, regular code review and penetration testing of the application layer |
| T6 | Malware / Ransomware | Antivirus/EDR, USB restriction policy, regular isolated (offline) backups |
| T7 | Domain Controller Compromise | Restrict admin privileges, continuous monitoring, regular patch management, dedicated admin workstations |
| T8 | Network Sniffing / MITM | Network segmentation (VLANs), encryption of data in transit (TLS/HTTPS, IPSec) |
| **T9** | **Insider Threat** | Principle of Least Privilege, separation of duties, mandatory NDAs, activity logging & auditing (who accessed what/when), Data Loss Prevention (DLP) tools, periodic access reviews, offboarding checklist to revoke access immediately upon employee exit |

---

## 6. Summary Table — Risk Priority (Ranked)

| Rank | Threat | CVSS Score | Severity |
|---|---|---|---|
| 1 | SQL Injection (T5) | 9.8 | Critical |
| 2 | Weak Password Attack (T2) | 8.8 | High |
| 3 | Credential Theft / Privilege Escalation (T4) | 8.8 | High |
| 4 | Malware / Ransomware (T6) | 8.6 | High |
| 5 | Domain Controller Compromise (T7) | 8.4 | High |
| 6 | Unauthorized Access (T3) | 8.2 | High |
| 7 | Phishing Attack (T1) | 8.1 | High |
| 8 | Insider Threat (T9) | 7.7 | High |
| 9 | Network Sniffing / MITM (T8) | 5.9 | Medium |

---

**Deliverable Status:** Threat Analysis (CVSS-based) + Risk Assessment + Mitigation Table — Completed by Person 2

**Next Step:** Person 3 (SEToolkit Phishing Lab) and Person 4 (Unauthorized Access Lab) begin their work in parallel, based on the threats identified in this document. The CVSS scores above will be re-measured after Active Directory and GPO implementation (Person 5) to validate risk reduction (Person 6).
