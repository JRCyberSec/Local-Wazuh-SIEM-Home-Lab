# Wazuh SIEM Home Lab

![Wazuh](https://img.shields.io/badge/Wazuh-4.12-blue?logo=wazuh)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange?logo=ubuntu)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.0-blue?logo=virtualbox)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT&CK-T1110-red)

**Deployment of an open-source SIEM platform in a virtualized home lab environment.**

---

##  Project Summary

This project documents the deployment of **Wazuh** (4.12) as a SIEM solution in a local virtualized environment. The goal was to build a functional security monitoring platform, connect endpoints, and validate detection capabilities through attack simulation.

- **3 active services:** Manager, Indexer, Dashboard.
- **2 endpoints connected:** Windows 11 host, Ubuntu Server.
- **Attack detected:** SSH brute-force attempt (MITRE T1110).
- **Disk expansion:** 20GB → 30GB to accommodate the deployment.
- **Full troubleshooting log:** Documented in the detailed report.

---

##  Tech Stack

| Component | Technology |
|-----------|------------|
| Hypervisor | Oracle VirtualBox 7.0 |
| OS | Ubuntu Server 24.04 LTS |
| SIEM | Wazuh 4.12 |
| Endpoints | Windows 11 (agent), Ubuntu Server (agent) |
| Attack | SSH brute-force |
| Framework | MITRE ATT&CK T1110 |

---

##  Detection Evidence

The following event was captured in the Wazuh dashboard:

![image](./assets/SSH_Attack_logs.png)


**Event details:**
- **Rule ID:** 5710
- **Level:** 10 (High)
- **Source IP:** 192.168.2.1 (Windows host)
- **Description:** Multiple authentication failures (SSH)
- **MITRE Mapping:** T1110 - Brute Force

---

##  Key Issues Resolved

| Issue | Resolution |
|-------|------------|
| Insufficient disk space (20GB full) | Expanded to 30GB, resized partition and filesystem |
| `wazuh-manager.service` missing | Installed manually via `apt install wazuh-manager` |
| Dashboard "not ready" | Started `wazuh-dashboard` service |
| SSH connection timed out | Installed `openssh-server`, corrected IP |

---

##  Full Report

For the complete deployment log, troubleshooting details, and command references, see:  
 [Wazuh_SIEM_Implementation_Report.md](Wazuh_SIEM_Implementation_Report.md)

---

##  Connect

- **LinkedIn:** [My Linkedin](https://www.linkedin.com/in/jacob-h-romero/)
- **GitHub:** [My GitHub](https://github.com/JRCyberSec)

---

*Built for learning and to demonstrate practical SIEM implementation and threat detection skills.*
