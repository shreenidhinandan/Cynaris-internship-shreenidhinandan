# Insider Threat Incident Response Playbook

## 1. Purpose and safeguards

This playbook guides SOC response to suspected malicious or negligent insider activity by employees, contractors or other authorised users. It is a general training procedure; align it with approved organisational policy and applicable law before operational use.

Unusual activity is not proof of malicious intent. Validate role, business context, approved projects, maintenance windows and legitimate explanations. Use proportionate, authorised monitoring. Keep the case confidential and restrict access to people with a need to know. Do not confront or accuse the subject, access personal accounts/devices, or conduct unauthorised searches.

## 2. Monitoring signals and escalation criteria

### Signals to monitor
- Unusual access to sensitive files, databases, source code or customer records.
- Bulk downloads, mass file copying, archive creation or transfers to unapproved destinations.
- Access outside normal working patterns when inconsistent with role or approved schedule.
- Repeated access-denied events or attempts to access systems outside assigned responsibilities.
- Removable-media use, personal cloud storage, unapproved file-sharing or unusual printing.
- Unusual privilege changes, new accounts or use of another person's credentials.
- Large or unusual outbound transfers correlated with sensitive-data access.
- Account activity inconsistent with the user's role, normal device or expected access pattern.
- Correlated security alerts or credible reports from employees/managers.

A single event may be legitimate. Correlate logs and validate business context before classifying activity.

### Escalation levels

| Level | Criteria | Action |
|---|---|---|
| L1 – Review | Isolated anomaly; no clear policy violation or sensitive-data exposure | Record event, validate context and monitor recurrence |
| L2 – Investigate | Repeated unusual access, access outside role, suspicious data movement or multiple correlated indicators | Escalate to L2; preserve logs and assess scope |
| L3 – Urgent / Major | Credible unauthorised data access/transfer, privileged-account misuse, destructive activity, significant exposure or ongoing harm | Notify incident lead immediately; coordinate authorised containment and HR/Legal engagement |

### Escalation workflow
1. Record alert, detection time/timezone, account, asset, data/system and evidence source.
2. Check approved access, role responsibilities, projects, change tickets and service activity.
3. Correlate identity, endpoint, file, database, email, cloud, VPN, proxy and firewall logs where available.
4. Assess affected data, systems, scope and whether activity is ongoing.
5. Escalate based on risk; do not wait for proof of intent if there is an immediate risk of harm.
6. Record decisions, approvals, actions and handovers in the restricted incident record.
7. Separate confirmed facts, hypotheses and unknowns; reassess severity as evidence changes.

## 3. HR and Legal coordination checklist

The SOC provides technical facts. HR and Legal make employment and legal determinations.

### HR
- [ ] Notify the designated HR contact when escalation criteria are met.
- [ ] Share only the minimum necessary information through an approved restricted channel.
- [ ] Ask HR to validate relevant context, such as role, approved projects, leave/transfer status or authorised access changes, where appropriate and lawful.
- [ ] Coordinate interviews or employee contact through HR and the incident lead.
- [ ] Do not independently question, accuse or discipline the subject.
- [ ] Coordinate access changes or suspension with HR, IT, business owner and incident lead under policy.
- [ ] Preserve confidentiality and avoid unnecessary disclosure.

### Legal / Privacy
- [ ] Notify Legal/Privacy when sensitive or personal data may have been accessed, copied, altered or disclosed.
- [ ] Ask Legal/Privacy to assess applicable privacy, employment, contractual, regulatory and notification obligations.
- [ ] Confirm whether a legal hold or special retention requirement applies.
- [ ] Obtain guidance before collecting employee communications or personal information.
- [ ] Confirm who may communicate with regulators, customers, law enforcement or external parties.
- [ ] Record instructions and approvals in the restricted case record, following privilege guidance.
- [ ] Do not make legal conclusions or notification commitments without authorised review.

### Need-to-know
Limit access to assigned SOC/IR personnel, designated HR and Legal contacts, relevant system owners and authorised leadership. Use approved case-management and communication channels.

## 4. Containment and monitoring

Containment must be proportionate, authorised and coordinated to avoid unnecessary disruption or evidence loss. Possible actions, subject to approval:
- Temporarily restrict access to the specific sensitive resource or application.
- Revoke active sessions/tokens when account compromise is suspected.
- Apply least-privilege access or remove unauthorised permissions.
- Disable or suspend an account only through the approved identity/HR/incident-lead process.
- Preserve relevant logs and endpoint evidence before changes where feasible.
- Block a confirmed unauthorised transfer path or destination when justified.
- Increase monitoring of affected accounts, systems and repositories.
- Coordinate device collection or forensic examination with authorised specialists.

Do not disable an account solely because of an anomaly. Consider ongoing risk, operational responsibilities, business continuity and evidence preservation.

## 5. Evidence handling and chain of custody

### Evidence to consider
- Authentication logs, MFA events, VPN and remote-access records.
- File access, modification, download, database query and audit logs.
- Endpoint telemetry, process trees, removable-media events and EDR alerts.
- Email, cloud-storage and collaboration audit records, where collection is authorised.
- Firewall, DNS, proxy and network-transfer records.
- Access-control changes, privilege assignments and administrator activity.
- Relevant policies, approved access requests, change tickets and business authorisations.
- Reporter or witness statements collected by authorised personnel.

A large transfer alone does not prove exfiltration. Verify source, destination, data type, volume and business context.

### Preservation steps
1. Open a restricted incident record and assign an incident ID.
2. Record evidence source, system owner, collection date/time and timezone.
3. Preserve original logs/exports in an approved access-controlled repository.
4. Prefer read-only exports or forensic copies; avoid modifying originals.
5. Record cryptographic hashes for collected files/images where supported.
6. Preserve system time settings and note clock differences.
7. Record who collected, accessed, copied, transferred or examined each item.
8. Document every transfer: date/time, sender, recipient, purpose and storage location.
9. Maintain a chronological log of investigative actions and decisions.
10. Restrict access to assigned investigators and retain evidence according to policy and legal direction.

### Chain-of-custody record

| Field | Record |
|---|---|
| Evidence ID | [EV-001] |
| Incident ID | [INC-YYYY-NNN] |
| Description | [Log export, image, file, report] |
| Source system / owner | [Hostname, repository or custodian] |
| Collected by | [Name / role] |
| Collection time | [Timestamp and timezone] |
| Collection method | [Approved tool/process] |
| Hash / integrity value | [Algorithm and value, if available] |
| Storage location | [Approved restricted repository] |
| Access / transfer history | [Who, when, why, from/to] |
| Notes / limitations | [Missing data, clock offset, constraints] |

If provenance or integrity cannot be established, document the limitation rather than presenting the item as verified.

## 6. Investigation reporting

The report should include incident summary, reason for escalation, systems/accounts/data involved, verified timeline, evidence and provenance, business context checked, confirmed impact and unknowns, containment actions and approvals, HR/Legal coordination, and recommendations with owners and due dates.

Do not infer motive or intent from telemetry alone. Use neutral descriptions such as “unusual access observed” or “unauthorised transfer suspected” until evidence supports a stronger conclusion.

## 7. Post-incident review

Complete a review after containment and required HR/Legal coordination.

### Review checklist
- [ ] Was the activity detected and escalated promptly?
- [ ] Were monitoring signals and thresholds appropriate?
- [ ] Were legitimate business explanations and approved access checked?
- [ ] Was the investigation conducted under approved authority and privacy safeguards?
- [ ] Were HR, Legal, Privacy and system owners engaged at the right time?
- [ ] Was evidence relevant, complete, access-controlled and traceable?
- [ ] Were containment actions proportionate and approved?
- [ ] Was business disruption assessed and minimised?
- [ ] Were data exposure and notification requirements assessed by authorised teams?
- [ ] Were root causes and control gaps identified without unsupported assumptions?
- [ ] Do corrective actions have owners, priorities and due dates?
- [ ] Were monitoring rules, access controls and data-loss controls reviewed?
- [ ] Were lessons shared only with appropriate stakeholders?

### Potential improvements
- Review role-based access control and least-privilege assignments.
- Remove stale or excessive permissions through approved access reviews.
- Improve alerts for bulk access, unusual downloads and sensitive-data transfers.
- Improve logging for file shares, databases, cloud storage and privileged actions.
- Review data-loss prevention controls and approved transfer channels.
- Improve joiner/mover/leaver processes and timely access changes.
- Review privileged-account management and MFA.
- Update incident-response, HR and Legal coordination procedures.

## 8. Closure criteria

Close the technical incident only when activity is contained or an approved monitoring plan exists; scope and impact are assessed as far as evidence allows; evidence and chain-of-custody records are preserved; required HR/Legal/Privacy reviews are complete or formally handed over; business owners review restoration; unknowns and residual risks are documented; follow-up actions have owners and due dates; and the incident lead approves closure.

Employment decisions and legal determinations belong to authorised HR, Legal and leadership functions, not the SOC analyst.

## 9. Training note

This is a general training playbook, not a statement of Cynaris-specific policy or legal advice. The earlier insider-threat exercise used controlled file-access tests and a fictional HR departure dataset. Those activities did not establish malicious insider behaviour or a real employee investigation. Any real case must follow approved monitoring authority, HR/Legal guidance and applicable law.
