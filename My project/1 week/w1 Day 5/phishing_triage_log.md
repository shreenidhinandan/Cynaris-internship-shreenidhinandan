# Phishing Alert Triage Log

## 1. Objective
To investigate simulated phishing alerts, review indicators of compromise (IOCs), classify alerts, and recommend suitable actions.

## 2. Dataset
- Total alerts: 20
- Dataset: phishing_alerts.csv
- Data type: Simulated phishing records
- Analysis tool: VirusTotal

## 3. IOC Investigation
The following indicators were reviewed using VirusTotal:

| Indicator | Result |
|---|---|
| company-login.test | No public reputation data |
| 198.51.100.23 | 4 associated files reported |
| IP address assessment | Reserved test IP; not a real attacker IP |

Note: The dataset uses reserved test IP addresses and simulated .test domains. VirusTotal results cannot confirm real malicious activity.

## 4. Alert Classification
- True Positive (Simulated): Suspicious phishing activity identified in the scenario.
- False Positive (Simulated): Benign or awareness-test activity.
- Needs Investigation: More information is required before classification.

## 5. Escalation Decisions

| Alert ID | Priority | Reason |
|---|---|---|
| PH-003 | P1 - Critical | Credential and MFA theft attempt |
| PH-009 | P1 - Critical | Executive impersonation and payment fraud |
| PH-013 | P1 - Critical | Login credential and MFA theft |
| PH-017 | P2 - High | Suspicious phishing activity |

## 6. Recommended Actions
1. Block suspicious links.
2. Quarantine suspicious attachments.
3. Reset compromised passwords where necessary.
4. Escalate critical alerts to the SOC team.
5. Monitor affected accounts.

## 7. Conclusion
Twenty simulated phishing alerts were reviewed and classified. IOC checks were performed using VirusTotal. High-priority alerts were identified for escalation. The exercise provided practical experience in phishing investigation, IOC analysis, alert classification, and SOC escalation.