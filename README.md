# SOC Home Lab – Wazuh SIEM & Nmap Reconnaissance

## Overview
This project demonstrates a hands-on cybersecurity lab designed to simulate real-world SOC operations including network reconnaissance, vulnerability scanning, and security monitoring.

## Tools Used
- Nmap
- Wazuh SIEM
- Ubuntu Linux

## Lab Setup
- Configured Ubuntu as monitoring environment
- Installed and configured Wazuh SIEM
- Set up local/test network for scanning

## Activities Performed

### 1. Network Scanning
- Used Nmap to identify live hosts and open ports
- Commands:
  nmap -sV -sC -A <target>

### 2. Vulnerability Reconnaissance
- Identified service versions and potential vulnerabilities
- Analyzed exposed services for risk

### 3. SIEM Deployment
- Installed Wazuh agent and manager
- Collected logs and monitored alerts

### 4. Security Monitoring
- Investigated alerts for suspicious activity
- Identified Indicators of Compromise (IOCs)

### 5. ARP & Network Mapping
- Conducted ARP scans
- Identified devices via MAC addresses

## Key Takeaways
- Understanding of SOC workflows
- Hands-on SIEM experience
- Network visibility and threat detection

## Future Improvements
- Integrate threat intelligence feeds
- Add automated alert response
- Expand to cloud monitoring (AWS/Azure)

