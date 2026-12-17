# Account Compromise & Brute-Force Response Playbook

## 1. Purpose and Scope

This playbook defines how the SOC detects and responds to suspected brute-force attacks and compromised user accounts. It covers detection thresholds, account containment, password reset, MFA enforcement, user notification and recovery.

This is a general SOC training playbook. Confirm thresholds, account-lockout settings, approval authority and identity-platform procedures with the organisation before applying them in production.

## 2. Detection Triggers and Thresholds

Use the following as **initial monitoring thresholds for the exercise**. Tune them to the organisation's normal login patterns, identity platform and risk appetite.

| Signal | Suggested trigger | Initial priority |
|---|---|---|
| Failed logins for one account | 5 or more failures within 5 minutes | Medium; investigate |
| Repeated failures for one account | 10 or more failures within 10 minutes | High; escalate to L2 |
| Distributed attempts | 10 or more failures against one account from 3 or more source IPs within 10 minutes | High; investigate password spraying/distributed attempts |
| Password spraying | 5 or more accounts each receive 5 or more failures from the same source within 10 minutes | High; investigate |
| Successful login after repeated failures | Successful authentication within 30 minutes after 5 or more failures for the same account | High; validate user and session |
| Suspicious successful login | Success from unusual geography/device, impossible travel, unfamiliar IP, or unusual time, combined with other risk signals | High; validate |
| Privileged account activity | Repeated failures or suspicious success involving an administrator/service account | Critical; immediate escalation |

**Threshold guidance**
- Count failures by account, source IP, time window and authentication method.
- Exclude or separately classify known health checks, approved scanners and expected service activity.
- A failed-login threshold is an alerting trigger, not proof of compromise.
- Correlate with successful logins, MFA events, device posture, VPN activity, endpoint alerts and user confirmation.
- Do not rely on IP geolocation alone; VPNs, mobile networks and shared gateways can make it misleading.
- Apply the organisation's approved severity and escalation procedure. Privileged-account compromise or confirmed unauthorised access requires immediate escalation.

## 3. Triage Procedure

1. **Create a ticket:** Record incident ID, detection time/timezone, account, source IPs, host/device, authentication method and alert source.
2. **Validate the activity:** Review failed and successful sign-ins, timestamps, failure reasons, source IPs, device details, MFA results and sign-in risk signals.
3. **Identify scope:** Determine whether other accounts are targeted by the same source, whether the account has privileged access, and whether multiple applications or systems are affected.
4. **Check for compromise:** Look for successful logins after failures, unfamiliar devices/sessions, MFA fatigue or unexpected approvals, password/MFA changes, new authentication methods, mailbox forwarding rules, suspicious OAuth grants and unusual account activity.
5. **Contact the user safely:** Use a known-good phone number or approved communication channel, not contact details from a suspicious message. Ask whether the login was theirs and whether they approved any unexpected MFA prompts.
6. **Set severity:** Use the detection evidence, account privilege, scope and business impact. Escalate immediately if unauthorised access is confirmed or a privileged account may be compromised.

## 4. Account Lockout and Containment Procedure

Account lockout can disrupt legitimate users and may be abused to deny service. Use proportionate controls and follow the identity team's approval process.

### When to lock or disable an account
- Confirmed unauthorised successful login.
- Strong evidence that credentials or sessions are compromised.
- Active attack against a privileged account.
- User reports that their password or MFA method was changed without permission.
- Incident lead or identity team directs containment.

Repeated failed logins alone do not automatically justify disabling an account. Consider temporary risk-based controls first.

### Steps
1. Notify the identity/IAM team and incident lead; record approval where required.
2. Confirm the exact account identifier and account owner to avoid locking the wrong account.
3. If an attack is active, apply an approved temporary block, risk-based sign-in restriction or account disablement.
4. Revoke active sessions, refresh tokens and persistent sign-in sessions where supported.
5. Block or challenge suspicious source IPs only where evidence supports the action and the control will not cause unacceptable collateral impact.
6. Preserve relevant sign-in and audit logs before retention windows expire.
7. Record the action, approver, executor, timestamp, reason and outcome in the incident ticket.
8. Keep the account restricted until identity verification and credential recovery are complete.

**Service and emergency accounts:** Do not disable service, break-glass or emergency accounts without the designated owner and incident lead. Use the approved emergency access procedure.

## 5. Password Reset and MFA Enforcement

### Password reset
1. Verify the user's identity through the organisation's approved identity-proofing process.
2. Use the official identity-management portal or authorised administrator workflow to issue a password reset.
3. Require a unique password that is not reused from other services and meets organisational password policy.
4. Deliver temporary reset instructions through an approved secure channel. Never ask the user to send their password to the SOC.
5. Revoke existing sessions, refresh tokens and remembered sign-ins where supported.
6. Review password-reset events and confirm the reset was completed by the legitimate user.
7. Rotate related credentials if evidence indicates they may also be exposed, including privileged, service or application credentials, with the relevant owners.

### MFA enforcement and recovery
1. Require MFA for the affected account in accordance with identity policy; prioritise phishing-resistant MFA where supported.
2. Review registered MFA methods and remove methods added without authorisation.
3. Re-register MFA only after verifying the user's identity.
4. Revoke suspicious MFA sessions and remember-device registrations where supported.
5. Review MFA fatigue indicators, repeated push requests and unexpected approvals.
6. Require the user to deny and report any MFA request they did not initiate.
7. Confirm the user can sign in securely and that no unauthorised methods or sessions remain.

Do not weaken MFA or send one-time codes through unapproved channels to speed up recovery.

## 6. Post-Containment Investigation and Recovery

- Review sign-in history for the period before and after the suspected compromise.
- Check account permissions, group membership, privileged role assignments and recent changes.
- Review mailbox rules, forwarding, delegated access and application/OAuth grants where relevant.
- Inspect endpoint and network telemetry for suspicious processes, remote access or lateral movement.
- Determine whether data was accessed, changed or exfiltrated; state clearly when evidence is unavailable.
- Remove unauthorised changes and persistence with the relevant system owner.
- Restore access only after identity verification, password reset, MFA validation and approval from the authorised owner/incident lead.
- Monitor the account for repeated failures, suspicious sign-ins and unexpected MFA activity after recovery.

## 7. User Notification Template

**Subject:** Action required: Security alert for your account

Hello [User Name],

The Security Operations team detected sign-in activity involving your account **[account/user ID]** that requires verification.

- **Detection time:** [Date, time and timezone]
- **Activity observed:** [Repeated failed sign-ins / unfamiliar successful sign-in / other verified activity]
- **Systems involved:** [Application or service, if known]
- **Current action:** [No access change / temporary sign-in restriction / password reset required]
- **Incident reference:** [INC-YYYY-NNN]

**Please:**
1. Confirm whether you recognise the sign-in activity.
2. Do not approve MFA requests that you did not initiate.
3. If instructed, reset your password using the organisation's official password-reset portal.
4. Complete MFA re-registration only through the approved process.
5. Contact the SOC using [known official support channel] if you notice further unusual activity.

The SOC will never ask you to share your password or one-time verification code by email or chat.

Regards,  
[Analyst / Security Operations Team]  
[Approved SOC contact details]

## 8. Internal Escalation Update Template

**Subject:** `[P1/P2] Suspected Account Compromise – [Incident ID]`

- **Account:** [User/account ID]
- **Detection time:** [Timestamp and timezone]
- **Observed activity:** [Failure count, time window, successful sign-in details]
- **Source indicators:** [IP/device/application; mark unknown values]
- **Privilege / business impact:** [Verified details]
- **User confirmation:** [Confirmed / denied / pending]
- **Containment:** [Lockout, sign-in restriction, session revocation]
- **Credential actions:** [Password reset and MFA status]
- **Evidence preserved:** [Sign-in logs, audit events, endpoint evidence]
- **Outstanding risks:** [Unknown scope, other accounts, active sessions]
- **Decision or support required:** [Specific action]
- **Next update:** [Time and channel]

## 9. Closure Checklist

- [ ] Alert and detection threshold details are recorded.
- [ ] Failed and successful sign-ins have been reviewed and correlated.
- [ ] Account owner identity has been verified.
- [ ] Account lockout or temporary restriction was applied when justified and approved.
- [ ] Active sessions and tokens were revoked where supported.
- [ ] Password reset was completed securely.
- [ ] MFA methods were reviewed and secured.
- [ ] Unauthorised account, mailbox, permission or application changes were investigated.
- [ ] Related accounts, endpoints and applications were checked for wider impact.
- [ ] User and required stakeholders were notified through approved channels.
- [ ] Evidence and timeline were preserved.
- [ ] Access was restored only after validation and approval.
- [ ] Follow-up actions have owners and due dates.

## 10. Training Note

The thresholds in this document are suggested training values, not confirmed Cynaris settings or contractual SLAs. The earlier internship brute-force exercise found only two failed logon events for the local account from `127.0.0.1`, with no evidence meeting the proposed brute-force thresholds and no confirmed external attacker. Do not describe that exercise as a confirmed account compromise. Validate thresholds against actual environment baselines before deployment.
