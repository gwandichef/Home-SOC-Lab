# Home SOC Lab – Windows Threat Detection & Incident Investigation

## Project Overview

Designed and implemented a home Security Operations Center (SOC) lab to gain hands-on experience in security monitoring, endpoint detection, alert triage, and incident investigation.

The lab uses Wazuh and Sysmon to collect and analyze Windows security events in a virtualized environment.

## Tools and Technologies

- Wazuh SIEM v5.0.0
- Microsoft Sysmon
- Ubuntu Server
- Windows 11
- Oracle VirtualBox
- PowerShell
- SSH
- Windows Event Viewer
- MITRE ATT&CK Framework

## Lab Capabilities

- Windows endpoint security monitoring
- Authentication event analysis
- Account activity monitoring
- File integrity monitoring
- Process creation monitoring
- Security alert investigation
- Incident documentation

## Incident Investigations

| Incident | Description | Event ID | Severity |
|---|---|---|---|
| SOC-001 | Windows Password Reset | 4724 | Medium |

### SOC-001: Windows Password Reset Investigation

Investigated a successful password reset detected by Wazuh, analyzed Windows Security event data, reviewed MITRE ATT&CK mappings, and documented the findings in a structured incident investigation report.

[View Investigation Report](Incident-Reports/SOC-001-Windows-Password-Reset-Investigation.pdf)

## Skills Demonstrated

- SIEM monitoring and analysis
- Incident triage
- Windows event log analysis
- Endpoint security
- MITRE ATT&CK analysis
- Linux administration
- Network troubleshooting
- Technical documentation

## Screenshots of Wazuh Dashboard

<img width="958" height="498" alt="image" src="https://github.com/user-attachments/assets/fbcc46b8-febb-4841-9663-4bae819e5b1f" />
<img width="954" height="254" alt="image" src="https://github.com/user-attachments/assets/8efa527a-c446-4779-9348-0bd82ed75ffe" />

## Disclaimer

All security testing is performed within a personally controlled lab environment for educational and professional development purposes.

