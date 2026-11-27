# Mini Security Operations Center (Mini-SOC)

## 1. Overview

The Mini-SOC is a centralized security monitoring environment designed to collect, analyze, and detect suspicious activities across monitored systems using Wazuh and integrated security tools.It aims to support security monitoring, threat detection, file integrity monitoring, and security incident investigation.

The Mini-SOC is initially developed as part of a Banking System Graduation Project, with an architecture that can be adapted and extended for other environments.

## 2. Implemented Components

### 2.1 Wazuh Infrastructure
- Deployed Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard.
- Connected an Ubuntu endpoint using Wazuh Agent.
- Verified endpoint event collection and monitoring through the Dashboard.

### 2.2 File Integrity Monitoring (FIM)
- Configured file monitoring for a dedicated test directory.
- Tested file creation, modification, and deletion.
- Verified the generated events in Wazuh.
- Configured custom detection rules for file integrity events.

### 2.3 YARA Integration
- Installed YARA on the monitored Ubuntu endpoint.
- Created a custom benign test signature.
- Developed a YARA scanning script integrated with Wazuh Active Response.
- Configured custom decoders and detection rules.
- Successfully tested detection using a file containing the test marker and verified the resulting alert in Wazuh.

**Note:** The current YARA signature is a benign test signature used to verify the integration, not a production malware signature.

### 2.4 UFW Firewall Monitoring
- Enabled UFW firewall logging on the monitored endpoint.
- Configured Wazuh Agent to collect `/var/log/ufw.log`.
- Created custom Wazuh rule `100905` to detect blocked TCP connections.
- Tested a blocked connection and verified the resulting alert in the Wazuh Dashboard.

### 2.5 VirusTotal File Hash Integration
- Configured VirusTotal integration for Wazuh `syscheck` events.
- Performed a basic file hash lookup test.
- The tested hash returned `found: 0` and `malicious: 0`, indicating that no report was found for the tested hash.

**Note:** A positive malicious-file lookup has not yet been verified.

## 3. Technologies Used

- Wazuh
- Ubuntu Linux
- UFW Firewall
- YARA
- VirusTotal API
- Bash
- Python
- XML

## 4. Repository Structure

This directory is organized into the following areas:

- `Wazuh/` – Custom rules and decoders.
- `YARA/` – YARA scripts and test signatures.
- `UFW/` – Firewall configuration and testing documentation.
- `VirusTotal/` – Integration documentation.
- `screenshots/` – Evidence of implemented and tested components.

## 5. Future Work

The following components are planned for future development:

- Suricata network intrusion detection integration.
- IP reputation lookup using VirusTotal.
- Web application monitoring and WAF integration.
- Backend and database security log monitoring.
- Further integration with application security monitoring and incident response workflows.
