# Active Directory & Security Monitoring Home Lab

## 1. Project Overview
This lab simulates an enterprise internal network environment built from scratch to practice **Security Operations Center (SOC)** monitoring, log analysis, vulnerability scanning, and incident response. 

The network architecture is modeled after an institutional environment (**Angola Educa+**) to evaluate network services, attack surfaces, and defensive mitigations.

## 2. Lab Topology & Network Architecture
* **Hypervisor:** VMware Workstation Pro
* **Domain Controller:** `DC01` (Windows Server 2022 Standard Evaluation)
* **Active Directory Forest / Root Domain:** `educa.local`
* **Network Segmentation (Dual-NIC Setup):**
  * **Adapter 1 (`WAN - Internet`):** VMware Workstation Pro NAT (`10.0.2.15/24`) for controlled internet access and updates.
  * **Adapter 2 (`LAN - Internal`):** Isolated VMware Workstation Pro Internal Network (`192.168.10.10/24`) with no default gateway to safely contain simulated attacks.

![Server Manager Configuration](images/01-server-manager-roles.png)

## 3. Core Infrastructure Services Configured
1. **Active Directory Domain Services (AD DS):** Promoted `DC01` as the primary Domain Controller for the `educa.local` forest.
2. **DNS Server:** Configured Forward Lookup Zones (`educa.local`) and a Reverse Lookup Zone (`10.168.192.in-addr.arpa`) with PTR records to support accurate hostname resolution during network scans.
3. **DHCP Server (`Head Office` Scope):** Configured dynamic IP allocation (`192.168.10.50` – `192.168.10.100`) pointing clients to `192.168.10.10` for internal DNS resolution.

![DC01 Network Configuration](images/02-dc01-ipconfig.png)

![DHCP Head Office Scope](images/03-dhcp-head-office-scope.png)

## 4. Client Workstation Integration (CLIENT01)

1. **Dynamic IP & DNS Resolution:** Joined Windows 10 Pro workstation (`CLIENT01`) to the `educa.local` domain, verifying automatic IP assignment (`192.168.10.50`) from the Head Office DHCP scope and DNS resolution via `192.168.10.10`.

![CLIENT01 Domain IP Configuration](images/04-client01-domain-ipconfig.png)

2. **Active Directory Registration:** Verified `CLIENT01` computer object registration inside the `educa.local` domain container.

![CLIENT01 in Active Directory](images/05-aduc-client01-joined.png)

## 5. Organizational Units, Security Groups & Group Policy (GPO) Hardening

1. **Tiered OU Architecture (Angola Educa+):** Structured Active Directory into departmental sub-OUs (Finance, IT, Staff, and Workstations), moving `CLIENT01` to Workstations and creating role-based domain users (`asilverio`, `vtomas`) and Global Security Groups (`GS_Finance_Users`).

![Active Directory OU Structure](images/06-ad-ou-structure.png)

2. **Computer Baseline Policy (SEC-Workstation-Login-Banner):** Linked a Computer Configuration GPO to `Workstations` enforcing a pre-logon legal security warning banner on `CLIENT01`.

![Workstation Pre-Logon Security Banner](images/07-gpo-security-login-banner.png)

3. **Least-Privilege User Hardening (USR-Finance-Hardening):** Linked a User Configuration GPO to `Finance` prohibiting access to Control Panel/PC Settings and Command Prompt (cmd.exe) for `Finance` staff (`asilverio`), while verifying via gpresult /r that `IT` staff (`vtomas`) retain administrative tool access.

![Finance Command Prompt Restriction](images/08-gpo-finance-cmd-blocked.png)

![Group Policy Management OU Links](images/09-gpmc-ou-gpo-links.png)

![IT User RSOP Verification](images/10-gpresult-it-user.png)

## 6. DHCP Reservations & Custom DNS Records

1. **MAC-Bound DHCP Reservation:** Converted `CLIENT01's` dynamic lease (`192.168.10.50`) into a permanent reservation inside the `Head Office` DHCP scope for consistent log correlation.

![DHCP Client Reservation](images/11-dhcp-client01-reservation.png)

2. **Internal Host (A) & Alias (CNAME) Resolution:** Configured `portal.educa.local` (`A` -> `192.168.10.10`) and `intranet.educa.local` (`CNAME` -> `portal.educa.local`), verifying name resolution on `CLIENT01` via nslookup.

![DNS nslookup Verification](images/12-dns-nslookup-verification.png)

## 7. Endpoint Telemetry (Sysmon) & Brute-Force Detection

1. **Sysmon Telemetry Deployment:** Installed Microsoft Sysmon (`Sysmon64`) on `DC01` using the community `SwiftOnSecurity` configuration to capture granular process, network, and DNS events.
![Sysmon Service and Operational Logs](images/13-sysmon-service-logs.png)

2. **SMB Brute-Force Attack & Detection (Event ID 4625):** Executed rapid failed SMB logons from `CLIENT01` (`192.168.10.50`) against `EDUCA\asilverio`, correlating burst `4625` audit failures (`Logon Type 3`, sub-status `0xC000006A`) via PowerShell and Event Viewer.
![Brute Force Detection Event ID 4625](images/14-brute-force-detection-4625.png)

## 8. Next Phases (In Progress)
* [x] Join Windows Client workstation (`CLIENT01`) to `educa.local` via DHCP
* [x] Design Active Directory OU hierarchy (Angola Educa+), security groups, and least-privilege GPOs
* [x] Configure DHCP reservations and custom internal DNS A / CNAME records
* [x] Deploy **Microsoft Sysmon** with `SwiftOnSecurity` configuration for granular endpoint telemetry
* [x] Simulate brute-force authentication attacks and analyze **Windows Security Event ID 4625**
* [ ] Conduct vulnerability scanning and packet inspection using **Nmap** and **Wireshark**
* [ ] Perform **STRIDE threat modeling** and document defensive mitigations
