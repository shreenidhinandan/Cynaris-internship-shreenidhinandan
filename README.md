# SOC Analyst Internship – Cynaris Solutions

## Overview

This repository documents the technical activities, practical exercises, security investigations, and deliverables completed during my SOC Analyst Internship at **Cynaris Solutions**.

The internship focused on understanding Security Operations Center (SOC) operations, SIEM monitoring, Windows event log analysis, security alert investigation, incident triage, and incident response procedures using Splunk Enterprise.

## Objectives

- Understand SOC operations and security monitoring workflows.
- Learn SIEM configuration and log analysis using Splunk Enterprise.
- Investigate suspicious activities through Windows Security Events.
- Practise alert classification and incident prioritisation.
- Understand malware, phishing, brute-force, and insider-threat scenarios.
- Develop incident response procedures and security documentation.
- Apply the MITRE ATT&CK Framework to selected attack behaviours.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Splunk Enterprise | SIEM monitoring and log analysis |
| Windows Event Viewer | Windows event investigation |
| PowerShell | Generating controlled security events |
| SPL | Searching and analysing security logs |
| MITRE ATT&CK | Mapping attack techniques |
| Microsoft Excel | Incident tracking and classification |
| ATT&CK Navigator | Visualising selected attack techniques |

## Key Activities and Implementations

### 1. Splunk Installation and Configuration
- Installed and configured Splunk Enterprise.
- Enabled Windows Application, Security, and System event logs.
- Configured indexes for Windows, Firewall, and Web Access logs.
- Created a SOC monitoring dashboard.
- Practised SPL queries and alert searches.

### 2. Security Log Analysis
Analysed Windows Security Event IDs:

- **4688:** Process creation monitoring.
- **4625:** Failed logon attempts.
- **4624:** Successful logon attempts.
- **4663:** File and object access monitoring.

### 3. Security Alert Investigation
Practised investigating simulated security scenarios involving:

- Malware execution and suspicious process behaviour.
- Brute-force authentication attempts.
- Potential insider-threat activities.
- Suspicious file-access behaviour.

Documented investigation findings, severity levels, and recommendations.

### 4. Incident Management and Root Cause Analysis
- Created incident tickets for simulated security alerts.
- Classified incidents using P1, P2, P3, and P4 severity levels.
- Prepared 5-Why Root Cause Analysis reports.
- Documented investigation findings and remediation recommendations.

### 5. MITRE ATT&CK Mapping
Mapped selected simulated attack behaviours to relevant MITRE ATT&CK techniques.

Prepared an ATT&CK Navigator layer and attack coverage heatmap to visualise the selected techniques.

### 6. Incident Response Playbooks
Prepared response playbooks covering:

- Phishing attacks.
- Ransomware incidents.
- Account compromise.
- Insider threats.

Documented investigation steps, containment recommendations, evidence preservation, and escalation procedures.

### 7. SOC Exercises and Reporting
- Prepared a ransomware tabletop exercise.
- Designed a simulated SOC alert drill.
- Documented proposed performance metrics such as MTTD, triage time, precision, and recall.
- Compiled investigation records and technical documentation into a final SOC report.

## Repository Structure

```text
Cynaris-SOC-Internship/
│
├── README.md
│
├── Week-2/
│   ├── malware_triage_log.md
│   ├── bruteforce_triage_log.md
│   ├── insider_threat_triage_log.md
│   ├── incident_tickets.xlsx
│   └── rca_report.md
│
├── Week-3/
│   ├── escalation_procedures.md
│   ├── attack_coverage_heatmap.png
│   ├── attack_coverage_layer.json
│   ├── playbook_phishing.md
│   ├── playbook_ransomware.md
│   ├── playbook_account_compromise.md
│   ├── playbook_insider_threat.md
│   ├── tabletop_exercise_notes.md
│   └── soc_drill_results.md
│
└── Final-Report/
    ├── soc_final_report.pdf
    ├── skills_reflection.md
    └── self_assessment.md
```

*Adjust the folder structure to match the files actually uploaded to your repository.*

## Key Learning Outcomes

- Understanding SIEM operations and SOC workflows.
- Windows event log monitoring and analysis.
- Writing and executing SPL queries.
- Security alert investigation and classification.
- Incident response documentation and escalation.
- Root Cause Analysis and MITRE ATT&CK mapping.
- Security reporting and threat investigation practices.

## Important Notes

- Some investigations in this repository use simulated training scenarios.
- Controlled lab activities are distinguished from real security incidents.
- SOC drill metrics are illustrative unless supported by actual drill results.
- The repository does not contain real organisational security logs, credentials, or confidential information.

## Conclusion

This internship provided practical exposure to SOC operations, SIEM monitoring, security event analysis, incident investigation, and incident response documentation. It strengthened my foundational knowledge of Blue Team operations and helped me develop skills relevant to a SOC Analyst role.

**Internship Organisation:** Cynaris Solutions  
**Role:** SOC Analyst Intern  
**Domain:** Cybersecurity – Blue Team / Security Operations
