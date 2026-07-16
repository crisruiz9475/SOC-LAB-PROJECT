# SOC-LAB-PROJECT
In this project, I applied my cybersecurity knowledge to design and implement a Security Operations Center (SOC) lab using open source technologies, including Wazuh and Suricata. All the images described in this README are the images from the report
# 🛡️ Advanced Security Operations Center (SOC) & Threat Emulation Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows%2011-%230079d5.svg?style=for-the-badge&logo=Windows%2011&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-268BEE?style=for-the-badge&logo=kalilinux&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-00A9E5?style=for-the-badge&logo=wazuh&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=for-the-badge&logo=suricata&logoColor=white)

## 📌 Objective
The primary objective of this project was to architect, deploy, and validate a comprehensive Security Operations Center (SOC) environment. By integrating industry-standard open-source defensive tools alongside advanced endpoint telemetry, this lab serves as a secure sandbox to observe, detect, and analyze the entire lifecycle of a cyber attack. 

## 🎯 Skills & Methodologies Demonstrated
* **SIEM Administration:** Deployed and configured Wazuh (indexer, server, and dashboard) for centralized XDR logging.
* **Endpoint Detection & Response (EDR):** Enriched standard Windows Event Logs by deploying Sysmon to capture high-fidelity telemetry, specifically targeting Process Creation (Event ID 1) and Network Connections (Event ID 3) for fileless attack detection.
* **Network Security Monitoring (NSM):** Implemented Suricata NIDS, configured with Emerging Threats (ET) rule sets, to analyze network traffic at the packet level and identify anomalous protocols.
* **Adversary Emulation:** Executed a structured cyber kill-chain progression utilizing Kali Linux and the Metasploit Framework to validate defensive alerting.

## 🏗️ Infrastructure & Architecture
The lab environment was provisioned via a Type-2 hypervisor, isolating three distinct operational nodes:
1. **SIEM & NIDS Server (Ubuntu):** The centralized monitoring brain hosting Wazuh and Suricata.
2. **Victim Endpoint (Windows 11):** The target machine configured with a Wazuh agent and Sysinternals Sysmon.
3. **Attacker Machine (Kali Linux):** The adversary asset utilized for reconnaissance, payload generation, and Command & Control.

> **🖼️ Figure 1: Virtual Machine Inventory** 
> *Visual verification of the VirtualBox hypervisor manager, displaying the three distinct virtual machines (RUIZ SOC LAB UBUNTU, RUIZ SOC LAB WINDOWS, RUIZ SOC KALI) provisioned and isolated for the attack and defense simulation*.

---

## ⚙️ Implementation Phases

### 1. SIEM Configuration (Wazuh Deployment)
The deployment of the Wazuh manager was executed on the Ubuntu server.

> **🖼️ Figure 2: Wazuh Script Execution**
> *Captures the Ubuntu terminal during the automated setup script execution, provisioning the core Wazuh components (indexer, server, and dashboard)*.

> **🖼️ Figure 3: Wazuh Initialization**
> *Shows the initial browser authentication interface where administrative credentials were established to access the SIEM platform*.

> **🖼️ Figure 4: SIEM Dashboard Overview**
> *Displays the fully initialized Wazuh dashboard, ready to serve as the central pane of glass for all ingested endpoint and network telemetry, highlighting modules for Security Operations and Threat Intelligence*.

### 2. Endpoint Telemetry & Agent Provisioning
Effective endpoint monitoring required deploying agents capable of forwarding local security events.

> **🖼️ Figure 5: Wazuh Agent Deployment**
> *Shows the Windows 11 PowerShell terminal invoking `Invoke-WebRequest` and the Windows Installer (`msiexec`) to seamlessly download and register the Wazuh agent to the Ubuntu server's IP address*.

> **🖼️ Figure 6: Advanced Telemetry via Sysmon**
> *Demonstrates the installation of Sysinternals Sysmon via PowerShell, importing a custom XML configuration (`sysmonconfig-export.xml`) to deepen the granularity of collected logs beyond native Windows Events*.

> **🖼️ Figures 7 & 8: Agent Verification**
> *The Wazuh dashboard confirming the successful registration of the Windows 11 endpoint*. *The inventory reflects an 'Active' status, captures the IP address (10.0.2.4), and parses hardware details (e.g., AMD Ryzen CPU, 4GB RAM), verifying operational communication channels*.

### 3. Network Intrusion Detection System (Suricata)
To compliment the endpoint logs, Suricata was deployed on the Ubuntu server.

> **🖼️ Figure 9: OISF Repository Configuration**
> *Captures the Ubuntu terminal adding the Open Information Security Foundation (OISF) package repository required to install the Suricata stable build*.

> **🖼️ Figure 10: Rule Set Updates**
> *Shows the execution of the `suricata-update` utility, dynamically fetching and parsing the latest Emerging Threats (ET) rule sets to ensure the engine can identify contemporary attack signatures*.

---

## ⚔️ Adversary Emulation & Attack Lifecycle
With the defense operational, a standard kill-chain progression was executed using Kali Linux.

### Reconnaissance
> **🖼️ Figure 11: Nmap Network Scanning**
> *The Kali Linux terminal displaying the results of an Nmap scan against the Windows 11 target, utilized to map the attack surface and identify potential service vectors*.

### Weaponization & Delivery
> **🖼️ Figure 12: Payload Generation (`msfvenom`)**
> *Documents the creation of a malicious executable (`update.exe`) configured as a `windows/x64/meterpreter/reverse_tcp` reverse shell, designed to bypass inbound firewall restrictions*.

> **🖼️ Figure 13: Payload Delivery Mechanism**
> *Shows a lightweight Python HTTP server (`python3 -m http.server 8080`) instantiated on the Kali machine, allowing the victim endpoint to download the payload over standard web protocols*.

### Exploitation & Command and Control (C2)
> **🖼️ Figure 14: Metasploit Listener Initialization**
> *The Metasploit console (`msfconsole`) configured with a `multi/handler` listening for incoming connections on the designated port*.

> **🖼️ Figure 15: Active C2 Session**
> *Confirmation of successful exploitation*. *The terminal displays an active Meterpreter session established from the compromised Windows 11 host, verified by executing standard post-exploitation commands (`sysinfo`, `getuid`)*.

---

## 🔍 Threat Detection, Hunting, and Alerting
The Wazuh SIEM was audited to evaluate its ability to identify the simulated attack.

### Endpoint Visibility
> **🖼️ Figure 16: Automated Threat Report**
> *A high-level Wazuh Threat Hunting report illustrating a massive spike in alert groups correlating precisely with the time of the adversary emulation*[cite: 1].

> **🖼️ Figure 17: Detailed Endpoint Alerts**
> *The SIEM Threat Hunting module capturing the exact moments of compromise*. *High-severity alerts explicitly flag malicious activities, including "Powershell process created an executable file in Windows root folder" (Rule ID 92205) and "Service startup type was changed"*.

### Network Visibility
> **🖼️ Figure 18 & 19: Suricata NIDS Integration**
> *Verification of Network Security Monitoring (NSM)*[cite: 1]. *Figure 18 shows Wazuh parsing the raw JSON output from Suricata, detailing a specific `SURICATA ICMPv4 unknown code` alert*. *Figure 19 demonstrates the SIEM aggregating these network anomalies natively within the dashboard, proving successful integration of network and endpoint telemetry*.

---

## 🚧 Challenges & Troubleshooting
During the deployment and testing phases of this laboratory, several technical challenges were identified and remediated. Documenting these hurdles highlights the practical realities of SOC engineering and system administration.

* **Sysmon Log Ingestion:** 
  * *Challenge:* Initially, while standard Windows event logs were flowing into the SIEM, high-fidelity Sysmon logs (like Event ID 1 for process creation) were not appearing in the Wazuh dashboard.
  * *Solution:* Identified that the Wazuh agent requires explicit instruction to monitor the Sysmon event channel. Modified the local `ossec.conf` file on the Windows endpoint to include `<location>Microsoft-Windows-Sysmon/Operational</location>`, restarted the Wazuh service, and verified successful ingestion.

* **Payload Execution & Evasion:** 
  * *Challenge:* During the initial weaponization phase, Windows Defender actively quarantined the raw `msfvenom` executable before the reverse shell could execute.
  * *Solution:* Disabled real-time protection on the victim VM to focus strictly on validating the SIEM and NIDS alerting capabilities rather than endpoint AV evasion. *(Note: Advanced evasion using encoders like `shikata_ga_nai` can be explored in future iterations).*

* **Suricata Rule Parsing:**
  * *Challenge:* The Suricata NIDS engine initially failed to initialize due to syntax errors when loading the Emerging Threats (ET) rule set.
  * *Solution:* Utilized the `suricata -T -c /etc/suricata/suricata.yaml` command to run a configuration test. The output isolated the exact line number of the faulty rule, which was temporarily commented out to allow the engine to start successfully and monitor traffic.

---

## 💡 Conclusion
This deployment successfully demonstrates the architecture and operational capabilities of a modern SOC. By integrating Wazuh, Sysmon, and Suricata, profound visibility was established across both endpoint and network layers. The entire attack lifecycle—from the initial Nmap reconnaissance to the execution of the Meterpreter payload—was thoroughly logged, correlated, and flagged by the SIEM. The resulting logs validate the structural integrity of the lab and provide a robust platform for further cybersecurity research and threat hunting simulations.
