# Wazuh SIEM Implementation Report

## Overview

This document describes the deployment of a Wazuh SIEM (Security Information and Event Management) platform in a home lab environment. The objective was to build a functional security monitoring system, connect endpoints, and simulate a real-world attack scenario to validate detection capabilities.

**Environment:** Windows 11 host, Ubuntu Server 24.04 LTS VM (VirtualBox), Wazuh 4.12.

---

## Technical Environment

| Component | Specification                                    |
|-----------|--------------------------------------------------|
| **Host OS** | Windows 11 Home (Version 25H2)                   |
| **Hypervisor** | Oracle VirtualBox 7.0                            |
| **Guest OS** | Ubuntu Server 24.04 LTS                          |
| **Resources** | 4GB RAM, 2 vCPUs, 30GB disk (expanded from 20GB) |
| **Network** | Bridged adapter (IP: 192.168.x.xx)               |
| **SIEM** | Wazuh 4.12 (Manager, Indexer, Dashboard)         |

---
## <center> Deployment Phases
<br>

___
### <center> Phase 1: VM Provisioning

**Task:** Create an Ubuntu Server VM with adequate resources.

**Actions taken:**
- Created VM in VirtualBox with 4GB RAM, 2 CPUs, 20GB dynamic disk.
- Installed Ubuntu Server 24.04 LTS with OpenSSH server option enabled.
- Configured network adapter as "Bridged" to obtain a routable IP on the local network.
- Verified connectivity with 'ping' from the host machine.

**Outcome:** VM running at '192.168.x.xx' with SSH access.

---

### <center> Phase 2: Wazuh Installation - Initial Attempt

**Task:** Deploy Wazuh components using the official installation script.

**Initial command:**


- curl -sO https(://)packages(.)wazuh(.)com/4.12/wazuh-install(.)sh <br>
- sudo bash ./wazuh-install.sh -a


**Disk space constraint:** The VM was set up with 20GB of space. During installation the system reported *"No space left
on device and Failed to create new system journal"*. The disk ran out of space  during the installation process, leaving 
the system unable to complete the wazuh agent installation.

**Attempted solution:** Expanded the disk from 20GB to 30GB using CMD on local host, as well as cleaning packages and files.
needed to identify if I had partition and if I was using LVM or not. Turned out I had LVM, so I needed to expand the *"sda2"*
instead of the *"sda1"* using:


- sudo growpart /dev/sda 2 <br>
- sudo resize2fs /dev/sda2


**Verification:**

Using:<br>
- df -h<br>

Output showed available space in /dev/sda2.

**Current problem:** After the expansion and filesystem resize, the Wazuh installation was incomplete. The indexer was installed but the manager service was missing.
___
### <center> Phase 3: Wazuh Manager Installation - Missing Component
<br>**Problem:** After the initial installation attempt, the wazuh-manager service was not present. The error Unit wazuh-manager.Service not found confirmed the component was missing.

**Diagnosis:**

Decided to run a diagnosis to know what services were active or not.

- sudo systemctl status wazuh-indexer------------<font color="green"> active </font>(running) <br>
- sudo systemctl status wazuh-manager---------- <font color="red"> not found </font> <br>
- sudo systemctl status wazuh-dashboard-------- <font color="red"> inactive </font><br>

**Solution:** Install the missing manager component and restart the dashboard:


- sudo apt install wazuh-manager -y <br>
- sudo systemctl restart wazuh-dashboard

**Outcome:** The manager was installed successfully and the dashboard was activated after restart.

**Service verification after manual installation:**

wazuh-indexer ---------------------- <font color="green"> active </font> (running) 

wazuh-manager -------------------- <font color="green"> active </font> (running)

wazuh-dashboard ------------------ <font color="green"> active </font> (running)
___
### <center> Phase 4: Wazuh Agent Configuration

<br>

**Task:** Connect endpoints to the SIEM for log collection.

**Agent on Windows host:**

Installed the Wazuh agent via .msi installer.

Configured the agent to point to the Wazuh server IP (192.168.x.xx).

Verified agent status as Active in the Wazuh Dashboard under "Agents".

Agent on Ubuntu server (self-monitoring):

**Installed the agent via repository:**

- curl -s https(:)//packages(.)wazuh(.)com/key/GPG-KEY-WAZUH | sudo gpg --dearmor | sudo tee /usr/share/keyrings/wazuh.gpg > /dev/null
- echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https(:)//packages(.)wazuh(.)com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
- sudo apt update
- sudo apt install wazuh-agent -y

**Configured the agent to send logs to 127.0.x.x (localhost):**


- sudo sed -i 's/MANAGER_IP/127.0.0.1/g' /var/ossec/etc/ossec.conf

**Started and enabled the service:**


- sudo systemctl daemon-reload
- sudo systemctl enable wazuh-agent
- sudo systemctl start wazuh-agent

**Verification:**


- sudo systemctl status wazuh-agent

**Output confirmed Active:** <font color="green"> active </font> (running).
___
### <center> Phase 5: Wazuh Dashboard Access

<br>

**Problem:** Initial access to the dashboard using the correct IP (192.168.2.19:443) returned a blank page with the message: "Wazuh dashboard server is not ready yet".

**Diagnosis:** The dashboard service (wazuh-dashboard) was not running. Access was attempted before verifying service status.

**Resolution:** Started the dashboard service:


- sudo systemctl start wazuh-dashboard 

**Verification:**


- sudo systemctl status wazuh-dashboard

**Confirmed Active:** <font color="green"> active </font> (running).

**Final access:** https(:)//192.168.x.xx:443 presented the login screen. Credentials from the installation script output were used to log in.
___
### <center> Phase 6: Attack Simulation and Detection

<br>

**Objective:** Simulate a real world attack to validate SIEM detection capabilities.

**Attack type:** SSH brute force attempt using manual authentication failures.

**Action performed from Windows host:**


- *ssh vboxuser@192.168.x.xx*

The command was repeated with incorrect passwords to simulate a brute force attempt.

**Expected detection rule:**

**Rule ID 5710:** "Multiple authentication failures" triggers when 5 or more login attempts fail within 60 seconds.

**Rule Level:** 10 (High severity).

**MITRE ATT&CK Mapping:** T1110 (Brute Force).

**Verification:**

Navigated to Explore → Discover in the Wazuh Dashboard.

Searched for sshd and authentication failed.

Events with **level 5** appeared, confirming authentication failures were being collected.

**Outcome:** The system successfully generated events corresponding to the simulated attack.
___
## Issues Encountered and Resolutions


| Issue                                               | 	Root Cause                                                     | 	Resolution                                                 |
|-----------------------------------------------------|-----------------------------------------------------------------|-------------------------------------------------------------|
| "No space left on device" during installation       | 	20GB disk was insufficient for Wazuh + Ubuntu + dependencies.  | 	Expanded virtual disk to 30GB.                         |    
| Partition remained 20GB after disk expansion        | 	Filesystem not resized to use new space.                       | 	Resized filesystem with growpart and resize2fs.         |   
| wazuh-manager.service not found                     | 	Installation interrupted, manager component missing.           | 	Installed manually with apt install wazuh-manager.       |  
| "Wazuh dashboard server is not ready yet"           | 	Dashboard service not started.                                 | 	Started wazuh-dashboard service.                          | 
| ssh: connect to host port 22: Connection timed out  | 	Incorrect IP used, OpenSSH server not installed.               | 	Corrected IP, installed openssh-server, started service.   |
___
## Dashboard Access Credentials
|||
|-|-|
| **URL** | https(:)//192.168.x.xx:443|
|**User:**| admin|
|**Password:** |(Retrieved from the Wazuh installation script output. If lost, it can be recovered from /var/log/wazuh-install.log or by running the script with the -a flag again.)|
|||
___

## Key Takeaways
**Resource planning is critical:** Wazuh requires sufficient disk space and memory. A 20GB disk is insufficient for a full deployment.

**Components are modular:** The Wazuh deployment consists of separate components (Indexer, Manager, Dashboard). Each component must be running independently. If one fails, the installation is incomplete.

**Service status verification is essential:** Before assuming the dashboard is accessible, verifying the status of all three services (wazuh-indexer, wazuh-manager, wazuh-dashboard) saves time and confusion.

**Network configuration matters:** The VM must be on the same network as the host to access the dashboard and send logs. Using a Bridged adapter solved this.

**Event detection works:** The simulation confirmed that Wazuh successfully detects brute-force attempts.
___
## References
**Wazuh Official Documentation:** https://documentation.wazuh.com/

**MITRE ATT&CK T1110:** https://attack.mitre.org/techniques/T1110/

**DISA STIG:** https://public.cyber.mil/stigs/
___
**Appendix:** Commands Summary

**Disk Expansion (VirtualBox):**

- VBoxManage modifymedium <UUID> --resize 30720

**Partition and Filesystem Resize (Ubuntu):**

- sudo growpart /dev/sda 2
- sudo resize2fs /dev/sda2

**Wazuh Installation:**


- curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh
- sudo bash ./wazuh-install.sh -a

**Service Status Check:**


- sudo systemctl status wazuh-manager
- sudo systemctl status wazuh-indexer
- sudo systemctl status wazuh-dashboard

**Agent Installation (Ubuntu):**


- sudo apt install wazuh-agent -y

**Agent Configuration:**

- sudo sed -i 's/MANAGER_IP/127.0.0.1/g' /var/ossec/etc/ossec.conf

**Agent Start:**

- sudo systemctl enable wazuh-agent --now