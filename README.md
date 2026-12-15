
# Home SOC Lab with Wazuh

## Project Overview

This project documents the deployment and configuration of a personal Security Operations Center (SOC) lab using Wazuh.

The goal is to gain hands-on experience with security monitoring, log analysis, threat detection, and endpoint security assessment.

## Lab Environment

| Component | Technology |
|---|---|
| SIEM / XDR | Wazuh 4.14.11 |
| Deployment | Docker and Docker Compose |
| Operating System | Windows 10 Home |
| Linux Environment | Ubuntu on WSL2 |
| Monitored Endpoint | Windows 10 Home |
| Virtualization / Containers | Docker Desktop |

## Architecture

The lab uses three main Wazuh services:

- **Wazuh Manager:** collects and analyzes security events.
- **Wazuh Indexer:** stores and indexes security data.
- **Wazuh Dashboard:** provides a visual interface for monitoring and investigation.

A Windows endpoint is connected to the Wazuh Manager through the Wazuh Agent.

## Tasks Completed

- Deployed Wazuh using Docker Compose.
- Configured the Wazuh Manager, Indexer, and Dashboard.
- Installed and connected a Windows endpoint.
- Verified agent connectivity and event collection.
- Explored Threat Hunting and Windows security events.
- Investigated Security Configuration Assessment (SCA) results.
- Investigated a PowerShell Transcription configuration check.



## Screenshots

### 1. Wazuh Dashboard Overview
Main dashboard displaying agent status and security alerts.

![Wazuh Dashboard](screenshots/01-wazuh-overview.png)

### 2. Windows Endpoint
Windows endpoint successfully connected to the Wazuh Manager.

![Windows Agent](screenshots/02-windows-agent.png)

### 3. Threat Hunting
Security monitoring dashboard displaying collected security events.

![Threat Hunting](screenshots/03-threat-hunting.png)

### 4. Security Configuration Assessment
CIS security configuration assessment results.

![Security Assessment](screenshots/04-security-assessment.png)

### 5. Windows Security Events
Windows security events collected and displayed in Wazuh.

![Windows Security Events](screenshots/05-windows-events.png)

### 6. Docker Deployment
Wazuh Manager, Indexer, and Dashboard running as Docker containers.

![Docker Containers](screenshots/06-docker-containers.png)



## Repository Structure

```text
home-soc/
├── config/
├── documentation/
├── screenshots/
│   ├── 01-wazuh-overview.png
│   ├── 02-windows-agent.png
│   ├── 03-threat-hunting.png
│   ├── 04-security-assessment.png
│   ├── 05-windows-events.png
│   └── 06-docker-containers.png
└── README.md

## Security Notice

This repository is intended for educational and defensive cybersecurity purposes.

Private keys, certificates, passwords, and sensitive configuration files are excluded from publication.

## Project Status

Ongoing project 


## Documentation

- [Wazuh Installation Guide](documentation/01-wazuh-installation.md)
- [Technical Challenges and Solutions](documentation/02-technical-challenges.md)

