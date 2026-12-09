# Week 01 – Wazuh SIEM Deployment and Monitoring

**Internship:** ITSimplera Institute – Blue Team Internship  
**Batch:** 02  
**Task Type:** Setup and Exploration  
**Difficulty:** Beginner

## Project Overview

This project focuses on deploying and exploring **Wazuh SIEM** to understand security monitoring, endpoint detection, File Integrity Monitoring (FIM), and security event analysis.

The implementation uses a Wazuh Virtual Appliance as the central server, with Windows and Ubuntu endpoints connected through Wazuh Agents.

## Objectives

- Deploy the Wazuh Virtual Appliance.
- Configure and verify the Wazuh Manager.
- Install Wazuh Agents on Windows and Linux.
- Register both endpoints with the Wazuh Manager.
- Configure and validate File Integrity Monitoring.
- Generate security events and verify alerts.
- Document the implementation with screenshots.

## Lab Environment

| Component | Environment |
|---|---|
| SIEM Platform | Wazuh |
| Server | Wazuh Virtual Appliance |
| Virtualization | VMware Workstation |
| Windows Endpoint | Windows 10 |
| Linux Endpoint | Ubuntu |
| Monitoring | File Integrity Monitoring (FIM) |

## Implementation

### 1. Wazuh Deployment
Deploy the official Wazuh Virtual Appliance in VMware Workstation and configure the server environment.

### 2. Wazuh Manager Configuration
Configure the Wazuh Manager and verify that the Wazuh services are operational.

### 3. Windows Agent
Install the Wazuh Agent on Windows and register it with the Wazuh Manager.

### 4. Linux Agent
Install the Wazuh Agent on Ubuntu and register it with the Wazuh Manager.

### 5. File Integrity Monitoring
Configure FIM to monitor selected files and directories. Modify a monitored file and verify the resulting alert.

### 6. Security Event Analysis
Generate security events on the monitored endpoints and examine the corresponding alerts in the Wazuh Dashboard.

## Screenshots and Evidence

Implementation screenshots are available in the [`Screenshots`](Screenshots/) directory.

Evidence includes:
- Wazuh Dashboard
- Wazuh Manager status
- Windows Agent registration
- Linux Agent registration
- FIM configuration and alerts
- Security event detection

## Project Status

Implementation and validation evidence will be updated as each task is completed.

## Learning Outcomes

- Understanding SIEM deployment and configuration.
- Understanding endpoint monitoring using Wazuh Agents.
- Learning File Integrity Monitoring.
- Identifying and analysing security alerts.
- Understanding basic Blue Team monitoring workflows.

## References

- [Official Wazuh Documentation](https://documentation.wazuh.com/)
- [Wazuh GitHub Repository](https://github.com/wazuh/wazuh)

---

**Internship Project – Week 01**  
**ITSimplera Institute | Blue Team Internship | Batch 02**
:::
