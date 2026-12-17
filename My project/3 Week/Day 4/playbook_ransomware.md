# Ransomware Incident Response Playbook

## 1. Purpose and Scope

This playbook provides a structured response to suspected or confirmed ransomware incidents, covering detection, isolation, evidence preservation, recovery and communications. It is intended for SOC training and must be aligned with the organisation's approved incident-response, business-continuity and disaster-recovery procedures before operational use.

**Safety and authority:** Treat ransomware as a major incident. Notify the incident response lead immediately. Only authorised responders should isolate systems, shut down services, restore backups or make changes to production infrastructure. Do not delete files, wipe devices or rebuild systems before evidence-preservation decisions are made.

## 2. Detection and Initial Actions

Potential ransomware indicators include:
- Files becoming inaccessible, renamed or encrypted unexpectedly.
- Ransom notes, unusual desktop messages or demands for payment.
- Sudden spikes in file modifications, file renames or deletion activity.
- Endpoint security alerts for ransomware-like behaviour, mass file changes or suspicious encryption processes.
- Unexpected use of backup tools, shadow-copy deletion or security-tool tampering.
- Unusual privileged logins, remote access or lateral movement preceding file changes.
- Multiple systems reporting similar symptoms.

On detection:
1. Record the detection time, reporting person, affected hostname, logged-in user and alert source.
2. Open a major-incident ticket and assign an incident lead.
3. Record what is known, what is suspected and what remains unknown.
4. Escalate immediately through the P1/critical incident path.
5. Start an incident timeline and use an approved out-of-band communication channel if email or collaboration systems may be compromised.

## 3. Network Isolation Checklist

The objective is to stop spread while preserving evidence and avoiding unnecessary business disruption. Coordinate isolation with the incident lead and infrastructure owners.

### Affected endpoint or server
- [ ] Confirm the hostname, asset owner, location and current network connections.
- [ ] Isolate the affected endpoint using approved EDR network-isolation controls where available.
- [ ] If EDR isolation is unavailable, ask the authorised network team to disable the relevant switch port or apply an approved network quarantine.
- [ ] For a wireless device, disconnect it from Wi-Fi using the approved process.
- [ ] Do not reconnect the system to the network until the incident lead approves it.
- [ ] Avoid powering off the system unless there is an immediate safety or operational reason; volatile evidence may be lost. Follow forensic-team direction.

### Wider environment
- [ ] Identify other systems showing similar alerts or file activity.
- [ ] Isolate additional affected systems based on evidence and incident-lead direction.
- [ ] Restrict suspicious remote access paths, including compromised VPN, RDP or remote-management sessions, through authorised controls.
- [ ] Disable or restrict compromised accounts and revoke active sessions/tokens in coordination with the identity team.
- [ ] Protect backup infrastructure and backup credentials from affected networks and compromised accounts.
- [ ] Restrict access to backup consoles and storage using clean administrative workstations and approved privileged-access procedures.
- [ ] Review network segmentation and block confirmed malicious indicators where appropriate.
- [ ] Preserve firewall, VPN, DNS, proxy, identity and EDR logs before retention windows expire.
- [ ] Record each isolation action, approver, executor, timestamp, affected asset and result.

**Do not:** indiscriminately disconnect the entire organisation, disable critical services or block broad network ranges without assessing operational impact and obtaining the required approval. Do not assume one isolated endpoint means the incident is contained.

## 4. Evidence Preservation

Preserve evidence before eradication or recovery where feasible. Coordinate with incident response and forensic specialists.

### Endpoint and host evidence
- Record hostname, asset ID, operating system, logged-in users and system time/timezone.
- Capture relevant EDR alerts, process trees, command lines, file events and network connections.
- Preserve ransom notes, suspicious binaries, scripts, filenames and file paths.
- Record cryptographic hashes of collected files using approved tools.
- Capture relevant Windows/Linux event logs and security-tool alerts.
- Where authorised and technically appropriate, have trained responders collect volatile evidence such as running processes, active network connections and memory.
- Avoid opening, executing, renaming or modifying suspicious files.

### Enterprise and identity evidence
- Preserve authentication, VPN, remote-access, email, firewall, DNS, proxy and network telemetry.
- Preserve relevant cloud audit logs, identity-provider events and administrative activity.
- Record suspicious accounts, privilege changes, new accounts, mailbox rules and access-token activity.
- Preserve backup job logs, backup-console audit logs and restore-point metadata.
- Record the first known affected time, last known clean time and systems believed to be affected.

### Evidence handling
- Store evidence in approved, access-controlled locations separate from potentially compromised systems.
- Preserve original evidence and work from copies where possible.
- Record who collected, accessed and transferred evidence, with timestamps and purpose.
- Maintain chain-of-custody records where required.
- Record gaps or unavailable evidence explicitly; do not invent timestamps, hashes or findings.
- Follow legal, privacy, regulatory and retention requirements.

## 5. Scope and Impact Assessment

The incident response team should establish:
- Which endpoints, servers, virtual machines, cloud resources and shared drives are affected.
- Whether encryption is ongoing or has stopped.
- Whether privileged credentials or service accounts may be compromised.
- Whether lateral movement or persistence is suspected.
- Whether data was accessed, staged or exfiltrated before encryption.
- Which business services, customers and operational processes are affected.
- Whether backups are intact, accessible and isolated from the compromised environment.
- The earliest known compromise time and the last known clean recovery point.

Do not conclude that data was or was not exfiltrated solely because files were encrypted. State the evidence and uncertainty.

## 6. Recovery Priority Order

Recovery must be based on business impact, dependencies, backup integrity and approval from the incident lead and service owners. A typical priority order is:

1. **Establish a trusted recovery environment:** clean administrative workstations, identity controls, secure network management and monitoring.
2. **Secure identity and privileged access:** reset or rotate compromised credentials, revoke sessions/tokens, review privileged accounts and enforce approved MFA controls.
3. **Protect and validate backups:** confirm backup systems are isolated, restore points predate compromise, and backup data is free from malicious persistence where possible. Test restoration before production use.
4. **Restore critical infrastructure dependencies:** required network services, identity services, DNS, management systems and other foundational services, in the order defined by the recovery plan.
5. **Restore highest-priority business services:** use the organisation's business impact analysis, recovery time objectives (RTOs) and recovery point objectives (RPOs).
6. **Restore remaining systems in controlled batches:** validate each system before reconnecting it to production networks.
7. **Monitor after restoration:** maintain heightened EDR, SIEM, identity and network monitoring for recurrence or signs of persistence.

For every restored system:
- [ ] Confirm the system is rebuilt or restored from a trusted source.
- [ ] Apply security patches and hardening.
- [ ] Rotate credentials and keys that may have been exposed.
- [ ] Verify endpoint protection, logging and monitoring are active.
- [ ] Scan and validate the system before reconnecting it.
- [ ] Obtain service-owner and incident-lead approval.
- [ ] Record restore source, restore point, validation results and return-to-service time.

**Do not restore from a backup simply because it is available.** Validate that it is clean and appropriate. Do not reconnect restored systems until the incident lead authorises it.

## 7. Communication Plan

### Internal communication
- Use an approved out-of-band channel if corporate email, chat or identity services may be compromised.
- The incident lead coordinates updates to SOC, IT, infrastructure, business owners, leadership, legal, privacy and communications teams as appropriate.
- Provide regular updates at the cadence set by the incident lead; for a critical incident, use frequent scheduled updates and communicate material changes immediately.
- Each update should state confirmed facts, affected services, actions completed, decisions needed, business impact, current risks and next update time.
- Do not share unverified attribution, speculative causes or sensitive technical details with broad audiences.

### External communication
- Only authorised legal, privacy, regulatory, customer-support or corporate-communications representatives may approve external notifications.
- Assess notification obligations with legal/privacy teams based on jurisdiction, contracts, customer impact and evidence of data exposure.
- Do not contact threat actors, negotiate or make payment commitments unless explicitly directed through the organisation's authorised leadership and legal process.
- Do not disclose sensitive indicators, personal data or investigation details through unapproved channels.

## 8. Communication Templates

### Internal incident update

**Subject:** `[P1 – Ransomware] Incident Update – [Incident ID] – [Date/Time]`

Hello team,

A suspected/confirmed ransomware incident is under investigation.

- **Incident ID:** [INC-YYYY-NNN]
- **Severity:** [P1 / Critical]
- **Status:** [Investigating / Containment in progress / Contained / Recovery]
- **First detected:** [Date, time and timezone]
- **Affected systems/services:** [Verified list or “Under investigation”]
- **Current impact:** [Confirmed business/service impact; state unknowns]
- **Actions completed:** [Isolation, account actions, evidence preservation]
- **Actions in progress:** [Action, owner and target time]
- **Risks / decisions required:** [Known risks or approvals needed]
- **Next update:** [Date/time and channel]

Please use [approved incident channel] for incident coordination. Do not reconnect isolated systems or make unapproved changes.

Regards,  
[Incident Lead / SOC Contact]

### External holding statement

**Subject:** Service/security incident notification – [Organisation or Service]

We are investigating a security incident that may affect [service or scope, if confirmed]. Our response teams have taken steps to contain the issue and are working to assess its impact and restore affected services safely.

At this stage, [state only confirmed customer or data impact; if not yet known, say the assessment is ongoing]. We will provide further information through [approved communication channel] when it has been verified.

For assistance, contact [approved customer-support contact].

[Authorised spokesperson / Communications Team]

**Approval required:** This statement is a draft only. Legal, privacy, regulatory and communications teams must review and approve it before external distribution. Do not claim that data was or was not accessed unless the investigation supports that statement.

## 9. Recovery and Closure Checklist

- [ ] Scope of affected assets and services is documented.
- [ ] Active spread has been contained and isolation actions are recorded.
- [ ] Evidence has been preserved with access and chain-of-custody records as required.
- [ ] Identity and privileged-access risks have been addressed.
- [ ] Backup integrity and restore points have been validated.
- [ ] Systems have been rebuilt/restored, patched and security-checked.
- [ ] Monitoring is active and no evidence of ongoing malicious activity remains within the assessed scope.
- [ ] Service owners and incident lead have approved return to service.
- [ ] Business impact and recovery status have been communicated to authorised stakeholders.
- [ ] Legal/privacy teams have assessed applicable notification requirements.
- [ ] Root cause, attack path and any data-exfiltration assessment are documented, or explicitly marked unknown.
- [ ] Corrective actions have owners, priorities and due dates.
- [ ] A post-incident review has been scheduled.

## 10. Post-Incident Review

Review detection and response timelines, initial access if known, privilege misuse, lateral movement, backup resilience, isolation effectiveness, evidence gaps, recovery decisions and communication effectiveness. Identify improvements to endpoint protection, segmentation, privileged access, patching, backup immutability, monitoring, user awareness and response procedures. Assign each action an owner and due date.

## 11. Training and Operational Note

This is a general ransomware response training playbook, not a statement of Cynaris-specific policy. Confirm contact paths, isolation authority, forensic procedures, backup architecture, recovery priorities, RTO/RPO values, notification obligations and communication approvals with the organisation before production use.
