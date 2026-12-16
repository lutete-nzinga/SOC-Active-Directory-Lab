# Active Directory & Security Monitoring Home Lab

## 1. Project Overview
This lab simulates an enterprise internal network environment built from scratch to practice **Security Operations Center (SOC)** monitoring, log analysis, vulnerability scanning, and incident response. 

The network architecture is modeled after an institutional environment (**Angola Educa+**) to evaluate network services, attack surfaces, and defensive mitigations.

## 2. Lab Topology & Network Architecture
* **Hypervisor:** Oracle VM VirtualBox
* **Domain Controller:** `DC01` (Windows Server 2022 Standard Evaluation)
* **Active Directory Forest / Root Domain:** `educa.local`
* **Network Segmentation (Dual-NIC Setup):**
  * **Adapter 1 (`WAN - Internet`):** VirtualBox NAT (`10.0.2.15/24`) for controlled internet access and updates.
  * **Adapter 2 (`LAN - Internal`):** Isolated VirtualBox Internal Network (`192.168.10.10/24`) with no default gateway to safely contain simulated attacks.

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

## 5. Next Phases (In Progress)
* [x] Join Windows Client workstation (`CLIENT01`) to `educa.local` via DHCP
* [ ] Deploy **Microsoft Sysmon** with `SwiftOnSecurity` configuration for granular endpoint telemetry
* [ ] Simulate brute-force authentication attacks and analyze **Windows Security Event ID 4625**
* [ ] Conduct vulnerability scanning and packet inspection using **Nmap** and **Wireshark**
* [ ] Perform **STRIDE threat modeling** and document defensive mitigations
