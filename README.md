# CodeWave Security

A cybersecurity project about protecting a fictional company, **CodeWave Software Solutions**.
We listed what the company needs to protect, ran two attacks in an isolated lab, then used Active Directory to close the gaps.

> **Safety:** everything ran on our own virtual machines with test accounts and dummy data.

**Full files:** [Documentation (PDF)](docs/CodeWave_Documentation.pdf) · [Documentation (Word)](docs/CodeWave_Documentation.docx) · [Presentation (PowerPoint)](docs/CodeWave_Presentation.pptx)

## Contents

1. [The company](#1-the-company)
2. [The risks](#2-the-risks)
3. [Attack 1: Phishing](#3-attack-1-phishing)
4. [Attack 2: Unauthorized access](#4-attack-2-unauthorized-access)
5. [The fix: Active Directory](#5-the-fix-active-directory)
6. [Before and after](#6-before-and-after)
7. [What is left](#7-what-is-left)
8. [Files in this repository](#8-files-in-this-repository)

**Tools used:** VMware Workstation, Kali Linux, SEToolkit, Apache2, Windows 10, Windows Server 2019 (file server) and Windows Server 2022 (Active Directory).

## 1. The company

![Organization chart](images/organization-chart.png)

CodeWave builds web and mobile applications. It has five departments, and each one holds different sensitive data. The most critical assets are the source code, client projects, financial records, the billing database, the domain controller, the network and the administrator accounts.

## 2. The risks

We analysed nine threats and scored them from 0 to 10 using CVSS v3.1, before any protection.

| Threat | Score | Severity |
|---|---|---|
| SQL injection | 9.8 | Critical |
| Weak password attack | 8.8 | High |
| Credential theft | 8.8 | High |
| Malware / ransomware | 8.6 | High |
| Domain controller compromise | 8.4 | High |
| **Unauthorized access (tested)** | **8.2** | **High** |
| **Phishing (tested)** | **8.1** | **High** |
| Insider threat | 7.7 | High |
| Network sniffing | 5.9 | Medium |

## 3. Attack 1: Phishing

**Idea:** build a page that looks like the company login page and wait for an employee to type a password.

**Step 1: Open SEToolkit**

![SEToolkit main menu](images/attack1-01-set-main-menu.png)

The Social-Engineer Toolkit runs on Kali Linux. We started from option 1, Social-Engineering Attacks.

**Step 2: Study the web attack methods**

![Website attack menu](images/attack1-02-web-attack-menu.png)

The *Credential Harvester* method copies a login page and collects what the victim types. We studied it here, then built our own safe page.

**Step 3: Start the web server**

![Apache running](images/attack1-03-apache-running.png)

Apache was stopped, so we started it with `sudo systemctl start apache2`. The status is now **active (running)**.

![Apache default page](images/attack1-04-apache-default-page.png)

The default page opens in the browser, so the server works.

**Step 4: Publish the fake portal**

![Fake employee portal](images/attack1-05-fake-portal.png)

We replaced the default page with a fake "Employee Login Portal" that uses the company name.

**Step 5: Test it**

![Security awareness alert](images/attack1-06-awareness-alert.png)

After a test login, the page shows a security awareness warning. No password was captured. In a real attack there would be no warning.

**How to protect against it:** multi-factor authentication, email filtering and employee training. These are recommendations; we did not implement them in the lab.

## 4. Attack 2: Unauthorized access

**Idea:** no hacking tool is needed. If shared folders are open to everyone, an HR employee can open Finance files. We created this mistake on purpose on the file server.

**Step 1: Enter the server address**

![Typing the server address](images/attack2-01-unc-path.png)

From the HR computer we typed `\\192.168.88.143` in File Explorer.

![Network diagnostics](images/attack2-02-network-diagnostics.png)

The first attempt did not connect, so Windows checked the connection.

**Step 2: See the shared folders**

![All shared folders](images/attack2-03-all-shares-visible.png)

After connecting, the HR computer could see all nine shared folders, not only the HR ones.

**Step 3: Understand the two permission layers**

![Access denied](images/attack2-04-permission-denied.png)

The share was open, but the NTFS folder permissions still blocked us. Windows applies the stricter of the two. We then opened NTFS too, to complete the misconfiguration.

**Step 4: Open the Finance file**

![Finance folder](images/attack2-05-finance-file-listed.png)

The Finance folder (named "Fianance" in the lab) now opens and shows a confidential file of 657 bytes.

![Confidential file](images/attack2-06-confidential-file-opened.png)

The client payments can be read with no password request. **Confidentiality is broken.**

**Step 5: Copy and change it**

![File copied and modified](images/attack2-07-file-copied-and-modified.png)

A copy is on the HR desktop, and the original on the server was edited and saved. Its size grew from 657 to 729 bytes. **Integrity is broken.**

## 5. The fix: Active Directory

**Idea:** give permissions to a department group, not to everyone.

**Step 1: Build the domain controller**

![Domain controller](images/ad-01-local-server.png)

The server `CW-DC01` runs Windows Server 2022 and manages the domain `codewave.local`.

![Server roles](images/ad-02-server-roles.png)

It has three roles: AD DS for users and groups, DNS for names, and File and Storage Services for folders.

![Static IP](images/ad-03-static-ip.png)

It uses the fixed address `192.168.10.10`, so other computers can always find it.

**Step 2: Organize departments, groups and users**

![Organizational units](images/ad-04-ou-structure.png)

Each department has its own Organizational Unit (OU).

![DEV_Team group](images/ad-05-dev-team-group.png)

The Development OU contains the `DEV_Team` security group.

![Group membership](images/ad-06-group-membership.png)

The Lead Developer is a member of `DEV_Team`. Access follows the group.

**Step 3: Restrict the folders**

![Shared folders](images/ad-08-shared-folders.png)

There is one folder for each department.

![Folder permissions](images/ad-07-ntfs-permissions.png)

Among employees, only the `UIUX_Designers` group can change files in `Design_Assets`. Administrators and the system keep control, and there is no "Everyone" entry.

**Step 4: Set a password policy**

![Password policy](images/ad-09-password-policy.png)

Passwords need at least 8 characters and complexity, expire after 42 days, and the last 24 cannot be reused.

## 6. Before and after

| Area | Before | After |
|---|---|---|
| Folder access | Everyone has Full Control | Only the department group and administrators (shown for `Design_Assets`) |
| Users | Not centrally managed | OUs and security groups |
| Passwords | Not centrally managed | One policy for the domain |

## 7. What is left

- The attack ran on `Server-FS01`, and the fix was built on `CW-DC01`. Next, join the HR computer to the domain and **repeat Attack 2** to confirm it is denied.
- Check the permissions of the other four folders.
- Add account lockout and multi-factor authentication.
- Lower the minimum password age from 30 days to 1, so a stolen password can be changed quickly.
- Recalculate the risk scores.

## 8. Files in this repository

| File | Content |
|---|---|
| [`docs/`](docs) | Full documentation and presentation |
| [`images/`](images) | All screenshots |
| [`01_Organization_Profile.md`](01_Organization_Profile.md) | Departments, assets and criticality |
| [`02_Risk_Assessment.md`](02_Risk_Assessment.md) | Threats, scores and mitigations |
| [`SEToolkit_Attack_Report..pdf`](SEToolkit_Attack_Report..pdf) | Attack 1 report |
| [`Unauthorized_Access_Attack_Report.pdf`](Unauthorized_Access_Attack_Report.pdf) | Attack 2 report |
