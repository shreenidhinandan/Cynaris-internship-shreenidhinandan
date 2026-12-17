# Phishing Incident Response Playbook

## 1. Purpose
A step-by-step SOC procedure for handling suspected phishing from detection through remediation. Align this training playbook with approved organisational policies before production use.

**Safety:** Do not click links, open attachments, reply to the sender or forward the message as an ordinary email. Use approved security tools and preserve the original message.

## 2. Detection Triggers
Investigate when one or more of these signals occur:
- A user reports a suspicious email.
- Email security identifies phishing, spoofing, impersonation or a malicious attachment.
- Sender, display name, reply-to or domain appears inconsistent or suspicious.
- SPF, DKIM or DMARC checks fail or are unexpected, where available.
- The message contains a suspicious URL, lookalike domain or unexpected credential/payment request.
- An attachment has a risky file type, script/macro content or malware verdict.
- Multiple users receive similar messages.
- A user clicked a link, opened an attachment, entered credentials or approved an unexpected MFA prompt.
- Endpoint, identity, DNS or proxy alerts correlate with the reported email.

A signal alone is not proof. Validate and record the evidence.

## 3. Triage Steps

### Step 1 — Create the incident
- Create an incident/ticket ID and record detection time and timezone.
- Record reporter, recipient mailbox, subject, sender and delivery time.
- Assign an initial severity based on scope, user interaction, credential exposure, payload risk and business impact.

### Step 2 — Inspect safely
- Retrieve the original email through the approved email security console.
- Preserve the original message, full headers, message ID and attachments in approved evidence storage.
- Review sender, reply-to, return-path, sending infrastructure and authentication results.
- Inspect URLs and attachments with approved analysis tools or a sandbox. Do not open suspicious content on a normal workstation.

### Step 3 — Confirm user interaction
Ask the recipient through a trusted channel whether they received/opened the message, clicked a link, opened or ran an attachment, entered credentials, approved an MFA prompt, replied or shared information. Record answers and timestamps. Delivery alone does not mean compromise.

### Step 4 — Determine scope and impact
- Search mailboxes for matching sender, subject, message ID, URLs, attachment hashes and variants.
- Identify all recipients, distribution lists and shared mailboxes.
- Check click and attachment activity using available email, proxy, DNS, EDR and browser telemetry.
- If credentials may have been entered, review sign-ins, MFA events, mailbox rules, forwarding and unusual account activity.
- If an attachment may have executed, review endpoint process, file, network and EDR telemetry.
- Assess possible sensitive-data or business impact.

### Step 5 — Classify and escalate
- **P1 / Critical:** active malware or ransomware; privileged-account compromise; widespread impact; major business disruption; or significant suspected data exposure. Escalate immediately to the incident lead.
- **P2 / High:** credible phishing with user interaction, suspicious attachment execution, credential entry or multiple affected users, with limited or uncertain impact. Escalate promptly to L2.
- **Lower severity / suspicious:** malicious-looking message with no identified interaction or impact. Continue investigation and document findings.

Use the organisation's approved severity and escalation policy.

## 4. Containment Actions

Obtain required approval, use proportionate actions and record the executor, approver, time and result.

### Email
1. Search for matching messages across mailboxes.
2. Quarantine or purge confirmed malicious messages using approved email administration tools.
3. Block confirmed malicious sender addresses or domains when justified. Check for possible spoofing and legitimate shared-domain use before broad blocking.
4. Block confirmed malicious URLs and attachment hashes in supported email, web and endpoint controls.
5. Add campaign detection rules where appropriate.
6. Preserve the original message and headers before removal, following evidence policy.

### Account
If credentials may have been exposed:
1. Contact the user through a trusted channel.
2. Reset the affected password and revoke active sessions/tokens according to identity-team procedure.
3. Review and remove unauthorised mailbox forwarding rules, inbox rules, delegated access and suspicious application grants.
4. Review MFA methods and authentication activity; revoke suspicious sessions and require re-authentication as appropriate.
5. Escalate privileged or service-account exposure immediately.

### Endpoint
If an attachment may have executed:
1. Coordinate endpoint isolation when evidence and risk warrant it.
2. Preserve relevant endpoint telemetry and files where feasible.
3. Investigate using approved EDR/antimalware tools.
4. Remove malicious files or persistence only under incident-response direction.
5. Reimage or restore the endpoint if required by recovery policy.

Do not automatically block every sender domain, disable every account or isolate every device. Base actions on verified indicators and impact.

## 5. Evidence Collection

| Evidence | Capture |
|---|---|
| Original email | EML/original message, full headers, message ID, subject and timestamps |
| Sender details | From, reply-to, return-path, sending IP/domain and authentication results |
| Recipients | To/CC/BCC where available, distribution lists and affected mailboxes |
| URLs | Full URL, redirect chain and security-tool verdict; do not browse directly from analyst workstation |
| Attachments | File name, type, size, cryptographic hash and sandbox/EDR verdict |
| Email telemetry | Delivery, click, quarantine, purge and message-trace events |
| User interaction | Open, click, execute, reply, credential entry or MFA approval, with times |
| Identity telemetry | Sign-ins, MFA, session activity, mailbox rules, forwarding and app grants |
| Endpoint telemetry | EDR alerts, process tree, file activity, persistence and network connections |
| Response record | Containment actions, approvals, responsible person, timestamps and outcomes |

Evidence handling:
- Store evidence only in approved restricted locations.
- Preserve originals and record hashes where supported.
- Maintain a timeline and chain-of-custody details when evidence is transferred.
- Explicitly record missing evidence. Never invent hashes, timestamps, verdicts or affected users.
- Follow retention, privacy and legal requirements.

## 6. Eradication and Recovery
1. Confirm malicious messages are quarantined or removed from identified mailboxes.
2. Confirm malicious sender, URL, domain and file indicators are blocked where appropriate.
3. Confirm exposed credentials and sessions have been addressed.
4. Confirm affected endpoints are clean or rebuilt according to procedure.
5. Validate mailbox rules, MFA methods, permissions and application grants.
6. Monitor affected accounts, endpoints and indicators for recurrence.
7. Obtain service-owner or incident-lead approval before restoring isolated systems.
8. Document residual risk and outstanding actions.

## 7. Communication
- Notify L2 and the incident lead according to severity.
- Keep the ticket updated with verified facts, decisions, actions, owners and timestamps.
- Notify affected users through an approved channel; do not include clickable malicious URLs.
- Coordinate business, legal, privacy, HR or external notifications through authorised leadership.
- Provide updates according to the severity-based communication cadence.
- Clearly separate confirmed facts, hypotheses and unknowns.

## 8. Post-Incident Review Checklist
- [ ] Timeline records detection, delivery, user interaction, escalation, containment and recovery.
- [ ] Initial entry point and phishing technique are documented or marked unknown.
- [ ] Affected recipients, accounts, endpoints and services are identified as far as telemetry allows.
- [ ] Email, identity, endpoint and network evidence is preserved.
- [ ] Malicious messages are removed or quarantined from identified mailboxes.
- [ ] Sender, domain, URL and file indicators are reviewed and blocked where appropriate.
- [ ] Password resets, session revocation and MFA/account checks are completed where needed.
- [ ] Endpoint remediation and recovery are validated.
- [ ] Business, credential, data and financial impact are assessed.
- [ ] Severity and escalation decisions are documented.
- [ ] Detection and control gaps are identified.
- [ ] Corrective actions have owners, priorities and due dates.
- [ ] Lessons learned are shared with relevant teams.
- [ ] Ticket closure and follow-up approvals are recorded.

## 9. Suggested Metrics
Track time from delivery to detection, detection to acknowledgement, detection to quarantine, affected recipients, user interaction rate, affected accounts/endpoints, time to revoke exposed sessions or reset credentials, and percentage of affected mailboxes remediated. Use consistent definitions and report only measured values.

## 10. Closure Criteria
Close only when malicious messages and indicators have been handled, affected accounts/endpoints investigated and remediated, impact and remaining uncertainty documented, evidence retained, stakeholders informed, and follow-up actions assigned.

**Training note:** Confirm tool names, approval authority, severity thresholds, contact paths, evidence-retention rules and notification obligations against current organisational policies before production use.
