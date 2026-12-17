# Tabletop Exercise Notes — Ransomware Response

## 1. Exercise Overview

- **Exercise type:** 30-minute discussion-based tabletop
- **Selected scenario:** Ransomware response
- **Audience:** L1 SOC analyst, L2 analyst, incident response lead, IT/endpoint representative (peer participants)
- **Exercise objective:** Practise detection, escalation, network isolation, evidence preservation, recovery prioritisation and internal/external communication.
- **Environment:** Fictional training scenario. No production systems are affected and no malware is executed.
- **Date / time:** [Enter actual exercise date and time]
- **Facilitator:** [Your name]
- **Peer participant(s):** [Enter actual participant name(s) and role(s)]
- **Scribe:** [Enter name]

**Record integrity note:** This document is a ready-to-run exercise record with suggested decisions and discussion prompts. The peer exercise has not been independently confirmed as completed. During the actual 30-minute session, enter participant answers, decisions, owners and timestamps in the marked fields. Do not report the suggested answers as decisions made by participants unless they agree to them.

## 2. Scenario Brief

At 09:00, an employee reports that several files on a shared department drive have changed extensions and cannot be opened. A ransom note appears on one workstation. The endpoint security console reports suspicious mass file modification on the same device. The SOC does not yet know whether the activity has spread to the file server or whether data was copied out before encryption.

**Starting facts**
- Affected workstation: `FIN-WS-014` (fictional)
- Reporting user: `employee01` (fictional)
- Potentially affected resource: Finance shared drive
- Detection source: User report and EDR alert
- Business impact: Finance team reports limited access to shared files
- Data exfiltration: Unknown
- Backup integrity: Unknown
- Severity: Treat as suspected P1 pending validation under the organisation's severity policy

## 3. 30-Minute Agenda

| Time | Activity |
|---|---|
| 00:00–03:00 | Explain objectives, roles, rules and scenario |
| 03:00–08:00 | Inject 1 — Initial detection and triage |
| 08:00–13:00 | Inject 2 — Spread risk and isolation decision |
| 13:00–18:00 | Inject 3 — Evidence preservation and scope |
| 18:00–24:00 | Inject 4 — Recovery and backup decision |
| 24:00–28:00 | Inject 5 — Communication and external notification |
| 28:00–30:00 | Hotwash: decisions, gaps and actions |

## 4. Exercise Injects and Decision Log

### Inject 1 — 09:00: Initial report (minutes 03–08)

**Information provided:** The user reports renamed files and a ransom note. EDR reports suspicious mass file modification on `FIN-WS-014`.

**Discussion questions**
- Who owns the incident and what severity should be assigned?
- What information must L1 collect immediately?
- Who must be notified and through which approved channel?
- What should the analyst avoid doing?

**Suggested safe decision for discussion**
- Open a P1/major-incident ticket and record the detection time, host, user, EDR alert and reported symptoms.
- Notify L2 and the incident lead immediately.
- Do not delete files, run the suspicious binary, pay a ransom or start rebuilding the endpoint.
- Start an incident timeline and use an approved out-of-band channel if corporate collaboration tools may be affected.

**Actual participant decision / notes:** [Complete during exercise]

**Owner and target time:** [Complete during exercise]

### Inject 2 — 09:05: Possible spread (minutes 08–13)

**New information:** A second workstation reports inaccessible files. The file server has unusual write activity. The network team confirms both endpoints are connected to the same department segment.

**Discussion questions**
- Which systems should be isolated first?
- Who has authority to isolate endpoints or server access?
- How will responders protect backups and avoid unnecessary organisation-wide disruption?
- What evidence should be captured before isolation, if feasible?

**Suggested safe decision for discussion**
- Coordinate immediate isolation of confirmed affected endpoints using approved EDR or network controls.
- Assess the file server separately; restrict affected share access if authorised and proportionate.
- Engage the incident lead and infrastructure/network owner before broader segmentation changes.
- Protect backup infrastructure and credentials; do not indiscriminately disconnect the entire organisation.
- Record approvals, executor, timestamps, affected assets and outcomes.

**Actual participant decision / notes:** [Complete during exercise]

**Owner and target time:** [Complete during exercise]

### Inject 3 — 09:10: Evidence and scope (minutes 13–18)

**New information:** EDR shows a suspicious process on `FIN-WS-014`. Authentication logs show an unusual login to the workstation earlier that morning. The team cannot yet determine whether files were exfiltrated.

**Discussion questions**
- Which logs and artifacts must be preserved?
- Who coordinates forensic collection?
- How will chain of custody be recorded?
- What can the team say about exfiltration at this stage?

**Suggested safe decision for discussion**
- Preserve EDR alerts, process tree, relevant event logs, authentication events, network connections, ransom note and suspicious file metadata.
- Capture hashes for collected files where supported and store evidence in an access-controlled repository.
- Record collector, time/timezone, method, hash, storage location and every transfer/access.
- Preserve VPN, identity, firewall, DNS, proxy and file-server logs.
- State that exfiltration is unknown; encryption alone does not prove data theft.

**Actual participant decision / notes:** [Complete during exercise]

**Owner and target time:** [Complete during exercise]

### Inject 4 — 09:15: Recovery pressure (minutes 18–24)

**New information:** Finance requests restoration within two hours. The latest backup completed shortly before the incident, but the backup administrator cannot yet confirm whether the backup environment was exposed.

**Discussion questions**
- Should the team restore immediately?
- What needs to be validated before using backups?
- Which services should be restored first?
- Who approves reconnection to production?

**Suggested safe decision for discussion**
- Do not restore until backup integrity and isolation are validated.
- Establish a trusted recovery environment and secure privileged credentials first.
- Prioritise foundational identity/network services, then business-critical services according to business impact, RTO and RPO.
- Restore in controlled batches, patch and validate systems, confirm monitoring is active and obtain incident-lead/service-owner approval before reconnection.
- Communicate that the requested two-hour restoration is not guaranteed until validation is complete.

**Actual participant decision / notes:** [Complete during exercise]

**Owner and target time:** [Complete during exercise]

### Inject 5 — 09:21: Communication and notification (minutes 24–28)

**New information:** A senior manager asks whether customer data was stolen. A journalist emails the general support mailbox asking about a ransomware incident.

**Discussion questions**
- Who is authorised to communicate externally?
- What can be stated to employees and leadership?
- Who assesses legal, privacy, regulatory and contractual notification duties?
- What should the SOC avoid saying?

**Suggested safe decision for discussion**
- Provide internal updates through the incident lead using verified facts, impact, actions, decisions needed and next update time.
- State that data exfiltration is still under investigation; do not claim data was or was not stolen without evidence.
- Refer media enquiries to the authorised communications spokesperson.
- Engage Legal/Privacy to assess notification obligations.
- Do not speculate about attribution, disclose sensitive technical details or make payment commitments.

**Actual participant decision / notes:** [Complete during exercise]

**Owner and target time:** [Complete during exercise]

## 5. Decision Summary

Complete this table during or immediately after the peer discussion.

| Decision area | Participant decision | Decision owner | Time / notes |
|---|---|---|---|
| Severity and incident lead | [Fill in] | [Fill in] | [Fill in] |
| L1 → L2 → L3 escalation | [Fill in] | [Fill in] | [Fill in] |
| Endpoint / network isolation | [Fill in] | [Fill in] | [Fill in] |
| Backup protection | [Fill in] | [Fill in] | [Fill in] |
| Evidence collection / custody | [Fill in] | [Fill in] | [Fill in] |
| Recovery priority and approval | [Fill in] | [Fill in] | [Fill in] |
| Internal communication | [Fill in] | [Fill in] | [Fill in] |
| External / legal notification | [Fill in] | [Fill in] | [Fill in] |

## 6. Playbook Gaps to Validate

These are potential gaps to discuss against the ransomware playbook, not confirmed organisational deficiencies.

| Potential gap | Why it matters | Follow-up action |
|---|---|---|
| Unclear authority for endpoint/server isolation | Delays containment or causes excessive disruption | Confirm on-call decision-maker and approval path |
| No defined backup isolation/validation owner | Backups may be exposed or unsafe to restore | Document backup protection, validation and restore approval |
| Recovery order lacks named service priorities and RTO/RPO values | Teams may disagree on restoration sequence | Obtain business impact analysis and service-owner priorities |
| Forensic collection roles or tooling unclear | Evidence may be lost or mishandled | Define forensic lead, evidence repository and chain-of-custody form |
| Out-of-band communications not tested | Corporate email/chat may be unavailable or compromised | Identify and test approved alternate channels |
| External statement approval path unclear | Risk of inaccurate or unauthorised disclosure | Confirm spokesperson and Legal/Privacy review process |
| Exfiltration assessment responsibilities unclear | Encryption may be confused with confirmed data theft | Define evidence sources and owner for data-exposure assessment |

## 7. Action Register

| ID | Action | Priority | Owner | Due date | Status |
|---|---|---|---|---|---|
| A-01 | Confirm endpoint/server isolation authority and escalation contacts | High | [Owner] | [Date] | Open |
| A-02 | Document backup isolation, integrity checks and restore approval | High | [Owner] | [Date] | Open |
| A-03 | Define service recovery order with business owners and RTO/RPO | Medium | [Owner] | [Date] | Open |
| A-04 | Confirm forensic collection and chain-of-custody process | High | [Owner] | [Date] | Open |
| A-05 | Test out-of-band incident communications | Medium | [Owner] | [Date] | Open |
| A-06 | Confirm external communications and legal/privacy approval path | Medium | [Owner] | [Date] | Open |

## 8. Hotwash and Exercise Evaluation

Discuss at the end:
- What decision was clear and timely?
- Where did participants hesitate or disagree?
- Was the correct person/team identified for each action?
- Were evidence and business continuity considered together?
- Were any assumptions made without evidence?
- Which playbook section needs clarification or an owner?

**What went well:** [Complete after peer exercise]

**What was difficult:** [Complete after peer exercise]

**Playbook changes agreed:** [Complete after peer exercise]

**Overall exercise result:** [Complete after peer exercise]

## 9. Completion Record

- **Exercise actually conducted?** [Yes / No]
- **Peer participant(s):** [Names and roles]
- **Start/end time:** [Enter actual times]
- **Decisions reviewed and agreed:** [Summarise]
- **Action items accepted:** [Summarise]
- **Facilitator sign-off:** [Name/date]

**Important:** Do not mark the exercise as completed or attribute decisions to a peer until the 30-minute discussion has actually taken place. The suggested decisions above are facilitator prompts only; replace them with the participants' real decisions and observations.
