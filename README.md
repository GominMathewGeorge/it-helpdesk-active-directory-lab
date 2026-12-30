# Active Directory & L1 IT Help Desk Lab (`corp.local`)

A hands-on Windows Server 2022 Active Directory Domain Services (AD DS) lab built in Oracle VirtualBox to simulate enterprise user administration, least-privilege file sharing, DNS resolution, and L1/L2 network troubleshooting.

## Lab Architecture & Environment
* **Hypervisor:** Oracle VirtualBox
* **Domain Controller:** `DC01-WindowsServer` (Windows Server 2022 Standard Evaluation — Desktop Experience)
* **Domain / Forest:** `corp.local`
* **Core Roles:** Active Directory Domain Services (AD DS), DNS Server, File and Storage Services
* **Organizational Units (OUs):** `IT`, `Sales`, `HR`

### Domain Controller Health Overview
![Server Manager Dashboard — AD DS and DNS Active](images/00-server-manager-adds-dns.png)

---

## Documented Help Desk Tickets (INC-001 to INC-005)

### INC-001 — Account Lockout Resolution
* **User Issue:** Sales representative Sarah Jones (`sjones`) reported being unable to sign in after multiple incorrect password attempts.
* **Diagnostic Steps:** Opened **Active Directory Users and Computers (ADUC)**, navigated to `corp.local > Sales`, and inspected **Sarah Jones Properties → Account** tab to verify account status and lockout state.
* **Resolution:** Verified the account was active (not disabled), confirmed password policy settings, and cleared the lockout via the **Unlock account** option.

![INC-001 Account Unlock Verification](images/01-ad-account-unlock.png)

---

### INC-002 — Organizational Unit Structure & New Hire Provisioning
* **User Issue:** HR requested department-based user organization and a new account for the Sales team.
* **Diagnostic Steps:** Reviewed the `corp.local` directory tree to ensure departmental separation for Group Policy and delegated administration.
* **Resolution:** Created three Organizational Units (`IT`, `Sales`, `HR`), provisioned department users including `Sarah Jones` (`sjones`), and created the `Sales-Share-Access` Global Security Group inside the `Sales` OU.

![INC-002 Active Directory OUs and Users](images/02-ad-ous-and-users.png)

---

### INC-003 — Shared Drive Access Denied (Least-Privilege Permissions)
* **User Issue:** Sales staff reported they could not access the shared departmental folder (`C:\Sales_Shared`).
* **Diagnostic Steps:** Audited the folder's **Properties → Sharing → Advanced Sharing → Permissions** and checked group membership for `sjones`.
* **Resolution:** Added `sjones` to the `Sales-Share-Access` security group and granted `CORP\Sales-Share-Access` **Change** and **Read** share permissions on `Sales_Shared` following the Principle of Least Privilege.

![INC-003 Shared Folder Permissions](images/03-shared-folder-perms.png)

---

### INC-004 — Internal DNS Resolution & IP Configuration Diagnostics
* **User Issue:** Verifying internal domain name resolution and DNS server configuration on the Domain Controller.
* **Diagnostic Steps:** Ran `ipconfig /all` and `nslookup corp.local` in an elevated Command Prompt.
* **Resolution:** Confirmed Primary DNS Suffix is set to `corp.local`, DNS Servers point to loopback (`::1`, `127.0.0.1`), and `nslookup corp.local` resolves cleanly to `10.0.2.15`.

![INC-004 DNS Diagnostics](images/04-dns-diagnostics.png)

---

### INC-005 — External Connectivity & Route Tracing
* **User Issue:** End-user reported intermittent external connectivity; L1 triage required verifying outbound reachability and gateway hops before L2 escalation.
* **Diagnostic Steps:** Ran `ping 8.8.8.8` and `tracert 8.8.8.8` in Command Prompt.
* **Resolution:** Confirmed stable external ICMP connectivity (`4 packets sent, 4 received, 0% loss`, average `24ms`) and verified the first-hop NAT gateway (`10.0.2.2`). Documented intermediate ICMP timeout behavior for L2 network notes.

![INC-005 Ping and Tracert Diagnostics](images/05-network-ping-tracert.png)

---

## Key Skills Demonstrated
* Windows Server 2022 installation, AD DS promotion, and Forest/Domain (`corp.local`) deployment
* Active Directory Users & Computers (OUs, user provisioning, account lockout management, security groups)
* Role-based shared folder permissions (`Sales-Share-Access`)
* Core Windows networking & DNS diagnostics (`ipconfig /all`, `nslookup`, `ping`, `tracert`)
