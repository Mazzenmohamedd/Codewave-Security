# 01 - Organization Profile
###  Organization Manager | Phase: Planning

---

## 1. Company Overview

| Field | Detail |
|---|---|
| **Company Name** | CodeWave Software Solutions |
| **Industry** | Software Development (Web & Mobile Applications) |
| **Company Size** | Medium-sized enterprise |
| **Core Business** | Designing and developing Web Applications and Mobile Applications for external clients and businesses |
| **Domain Name (for Active Directory)** | `codewave.local` |

CodeWave Software Solutions is a medium-sized software development company structured into five core departments. Each department operates its own set of assets, devices, and sensitive data, which creates a complex environment that requires strict security governance — including access control, group policies, and continuous monitoring — in order to protect critical assets such as source code, client data, and financial records.

---

## 2. Departments Overview

| Department | Core Responsibility |
|---|---|
| **HR** | Employee management, recruitment, payroll, personal records and contracts |
| **Development** | Writing source code, developing Web/Mobile applications, maintaining client projects |
| **UI/UX Design** | Designing application interfaces, user experience, and visual branding for projects |
| **Finance** | Managing accounts, payments, invoices, payroll, and client financial contracts |
| **IT & Security** | Managing company devices, servers, network infrastructure, backups, and cybersecurity |

---

## 3. Assets per Department

### 3.1 HR Department
| Asset | Type |
|---|---|
| Employee Workstations (PCs) | Hardware |
| Employee Personal Records (contracts, personal data, evaluations) | Data |
| HR Management System (HRIS) | Application |
| Recruitment Files (CVs, interview notes) | Data |

### 3.2 Development Department
| Asset | Type |
|---|---|
| Developer Workstations | Hardware |
| Source Code Repositories (Git) | Data |
| Development & Testing Servers | Infrastructure |
| Client Project Codebases | Data |
| API Keys / Service Credentials | Data |

### 3.3 UI/UX Design Department
| Asset | Type |
|---|---|
| Design Workstations | Hardware |
| Design Files (Figma, Adobe XD, PSD) | Data |
| Client Branding & Mockup Assets | Data |
| Design Software Licenses | Application |

### 3.4 Finance Department
| Asset | Type |
|---|---|
| Finance Workstations | Hardware |
| Financial Records & Accounting System | Data |
| Client Billing & Payment Database | Data |
| Bank / Payment Gateway Credentials | Data |

### 3.5 IT & Security Department
| Asset | Type |
|---|---|
| Domain Controller (Windows Server 2019) | Infrastructure |
| Network Devices (Switches, Firewall, Router) | Infrastructure |
| Backup Systems | Infrastructure |
| Administrator Credentials & Security Tools | Data |
| Monitoring / Logging Systems | Application |

---

## 4. Asset Criticality Table

| Department | Asset | Criticality |
|---|---|---|
| HR | Employee PCs | Medium |
| HR | Employee Personal Records | High |
| HR | HR Management System | Medium |
| Development | Developer PCs | High |
| Development | Source Code Repositories | **Critical** |
| Development | Dev/Test Servers | High |
| Development | Client Project Codebases | **Critical** |
| UI/UX | Design PCs | Medium |
| UI/UX | Design Files | Medium-High |
| UI/UX | Client Branding Assets | Medium |
| Finance | Finance PCs | High |
| Finance | Financial Records | **Critical** |
| Finance | Client Billing Database | **Critical** |
| IT & Security | Domain Controller | **Critical** |
| IT & Security | Network Infrastructure | **Critical** |
| IT & Security | Backup Systems | High |
| IT & Security | Administrator Credentials | **Critical** |

**Criticality Criteria:** Criticality is assessed based on the combined impact on Confidentiality, Integrity, and Availability (CIA) if the asset were compromised or became unavailable.

---

## 5. Organizational Structure

```
                        ┌─────────────────────┐
                        │   General Manager    │
                        └──────────┬───────────┘
            ┌───────────┬──────────┼──────────┬───────────┐
            │            │          │          │            │
        ┌───▼───┐   ┌────▼────┐ ┌───▼───┐  ┌───▼────┐  ┌────▼─────┐
        │  HR   │   │  Dev    │ │UI/UX  │  │Finance │  │IT&Security│
        └───────┘   └─────────┘ └───────┘  └────────┘  └──────────┘
```

This structure will later map directly onto **Organizational Units (OUs)** within Active Directory, implemented in Phase 5 (Person 5).

---

**Deliverable Status:** Organization Profile + Assets & Criticality Tables — Completed by Person 1
