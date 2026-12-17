# Escalation Procedures

## 1. Purpose and Scope

This procedure defines how the SOC escalates P1 (Critical) and P2 (High)
security incidents from L1 to L2 and L3. It is a training procedure for
the Cynaris SOC internship exercise.

**Important:** Contact names, contact channels and SLA targets below are
proposed placeholders for this exercise. Replace them with
Cynaris-approved contacts, escalation channels and contractual SLAs
before using this procedure in a live environment.

## 2. Severity and Escalation Criteria

  -----------------------------------------------------------------------
  Severity                Example criteria        Initial action
  ----------------------- ----------------------- -----------------------
  **P1 -- Critical**      Confirmed or strongly   Escalate immediately to
                          suspected active        L2 and notify the SOC
                          compromise with major   lead / incident
                          business impact;        commander
                          ransomware or           
                          destructive activity;   
                          privileged-account      
                          compromise; widespread  
                          impact; active data     
                          exfiltration            

  **P2 -- High**          Credible malware or     Escalate promptly to
                          unauthorised execution  L2; involve L3 when
                          on an endpoint;         specialist response or
                          suspected compromise    containment authority
                          limited to one or a     is needed
                          small number of assets; 
                          suspicious privileged   
                          activity without        
                          confirmed widespread    
                          impact; high-confidence 
                          alert requiring urgent  
                          investigation           
  -----------------------------------------------------------------------

Severity must be based on evidence, asset criticality, scope, confidence
and business impact. Reassess severity as evidence changes. Do not label
a simulated training alert as a real incident.

## 3. L1 → L2 → L3 Escalation Path

### L1 -- SOC Analyst

-   Monitor SIEM alerts and validate that the alert contains enough
    information to investigate.
-   Check affected host, user, timestamp, process, source/destination IP
    and available indicators.
-   Correlate relevant events and preserve logs or evidence.
-   Open or update the incident ticket with facts, queries run, findings
    and timestamps.
-   Escalate P1 immediately and P2 promptly; do not delay escalation
    while trying to complete the investigation.

**Escalate to L2 when:** any P1/P2 incident is identified; malicious
activity is credible but scope or impact is unclear; deeper endpoint,
identity, network or SIEM analysis is required; or L1 cannot confidently
rule out compromise.

### L2 -- Senior SOC Analyst / Incident Responder

-   Validate severity and assess scope, impact and confidence.
-   Build the event timeline and investigate related hosts, accounts and
    indicators.
-   Recommend or coordinate containment under approved authority.
-   Decide whether specialist support is required.
-   Keep the incident ticket and stakeholders updated.

**Escalate to L3 when:** P1 activity is confirmed or major business
disruption is possible; ransomware, persistence, lateral movement or
data exfiltration is suspected or confirmed; privileged accounts,
critical servers or sensitive data may be affected; L2 cannot contain or
determine the incident; or forensic analysis, threat hunting or
specialist expertise is required.

### L3 -- Security Lead / Incident Response Lead / Specialist Teams

-   Lead or coordinate major incident response and approve high-impact
    actions.
-   Coordinate endpoint, infrastructure, identity, network, cloud,
    legal, privacy or business teams as applicable.
-   Approve containment, eradication and recovery decisions according to
    policy.
-   Manage executive and external communications through authorised
    channels.
-   Direct post-incident review and corrective actions.

**P1 rule:** L1 notifies L2 and the designated incident lead
immediately. L2 engages L3 without waiting for the full investigation if
P1 criteria are met.

## 4. Contact and Notification Directory

The following are role-based placeholders, not verified employee
contacts. Use the organisation's approved on-call directory.

  -----------------------------------------------------------------------
  Role                    Contact method          When to contact
  ----------------------- ----------------------- -----------------------
  L1 SOC Analyst          SOC queue / SIEM        Detection, initial
                          incident ticket         triage and
                                                  documentation

  L2 Senior SOC Analyst   SOC escalation channel  All P1 and P2 incidents
                          / on-call phone         

  L3 Incident Response    Major-incident bridge / P1 immediately; P2 when
  Lead / SOC Manager      on-call phone           L3 criteria are met

  IT / Endpoint / Network Approved IT service     Containment, access or
  owner                   desk or on-call channel infrastructure action

  Business / Service      Through incident lead   Business impact,
  owner                                           service disruption or
                                                  recovery

  Legal / Privacy contact Through incident lead   Potential exposure of
                          and approved process    regulated or personal
                                                  data
  -----------------------------------------------------------------------

Do not add personal phone numbers, private email addresses or unapproved
contact details. If the primary contact does not acknowledge within the
response target, use the approved backup/on-call route and record the
attempt.

## 5. Proposed SLA Targets

These are **proposed exercise targets**, not confirmed Cynaris
contractual SLAs.

  -----------------------------------------------------------------------
  Measure                        P1 -- Critical                P2 -- High
  ------------------- ------------------------- -------------------------
  Acknowledge alert /          Within 5 minutes         Within 15 minutes
  ticket                                        

  Escalate from L1 to       Immediately; target      Within 30 minutes of
  L2                       within 10 minutes of            identification
                                 identification 

  Engage L3 /                Immediately for P1     Within 1 hour when L3
  incident lead                                          criteria are met

  Initial assessment          Within 30 minutes            Within 2 hours
  / scope update                                

  Begin authorised                Within 1 hour            Within 4 hours
  containment                                   

  Stakeholder update           Every 30 minutes          Every 60 minutes
  cadence                                       
  -----------------------------------------------------------------------

**MTTD -- Mean Time to Detect:** Average time between the start of
malicious activity and its detection. Establish a baseline before
setting a numeric organisational target.

**MTTR -- Mean Time to Respond/Recover:** The term can mean response or
recovery depending on the organisation's reporting standard. For this
exercise, track time to respond (detection to first
acknowledgement/action), time to contain (detection to verified
containment), and time to recover (detection to restoration of affected
services). Record the chosen start and end points consistently.

Do not report a numeric MTTD or MTTR target as an achieved result
without measured incident data. The times above are proposed operational
targets, not measured performance.

## 6. Incident Communication Cadence

1.  **At detection:** L1 creates the ticket, records detection time and
    notifies L2 according to severity.
2.  **At escalation:** The receiving analyst acknowledges ownership; the
    sender records the time, recipient and channel.
3.  **During investigation:** P1 updates the ticket and incident bridge
    at least every 30 minutes. P2 updates the ticket and relevant
    responders at least every 60 minutes.
4.  **On material change:** Communicate immediately if scope increases,
    a critical asset is affected, data exposure is suspected,
    containment fails or severity changes.
5.  **On containment:** Share what was contained, what remains at risk
    and the next actions.
6.  **On closure:** Send a closure summary after approval, including
    impact, timeline, actions, recovery status and follow-up owners.

Keep updates factual. Separate confirmed findings from hypotheses and
unknowns. Share sensitive indicators and personal data only through
approved channels.

## 7. Escalation Email Template

**Subject:**
`[P1/P2] Security Incident – [Short description] – [Ticket ID]`

Hello \[L2/L3 Contact or Incident Response Team\],

A **\[P1/P2\]** security incident has been identified and requires
\[urgent review / escalation\].

-   **Ticket ID:** \[INC-YYYY-NNN\]
-   **Detection time (timezone):** \[Date and time\]
-   **Affected asset(s):** \[Hostname / system\]
-   **Affected user/account:** \[If known\]
-   **Alert / incident summary:** \[Brief factual description\]
-   **Evidence observed:** \[Event IDs, process chain, IPs, file names
    or other indicators\]
-   **Business impact:** \[Confirmed impact or "Not yet determined"\]
-   **Actions taken:** \[Triage, evidence preservation, approved
    containment\]
-   **Current status:** \[Investigating / Contained / Monitoring\]
-   **Assistance required:** \[Specific decision, investigation or
    action\]

Please acknowledge receipt and confirm the incident owner. The next
update is due by \[time\].

Regards,\
\[Analyst name\]\
L1 SOC Analyst\
\[Approved SOC contact details\]

## 8. Incident Ticket Template

  -----------------------------------------------------------------------
  Field                               Information to record
  ----------------------------------- -----------------------------------
  Incident ID                         \[INC-YYYY-NNN\]

  Severity / status                   \[P1 or P2\] / \[Open,
                                      Investigating, Contained,
                                      Resolved\]

  Detection source                    \[SIEM, EDR, user report, other\]

  Detected / reported time            \[Timestamp and timezone\]

  Affected assets and accounts        \[Verified hostnames, users and
                                      systems\]

  Summary                             \[Short factual description\]

  Evidence and IOCs                   \[Event IDs, process chain, file
                                      hashes, IPs, URLs; mark unavailable
                                      values unknown\]

  Timeline                            \[Timestamp, action/event, analyst
                                      or team\]

  Impact and scope                    \[Confirmed impact; state what is
                                      not yet known\]

  Actions taken                       \[Investigation and approved
                                      containment steps\]

  Escalation history                  \[From/to, time, channel,
                                      acknowledgement\]

  Owner                               \[Named on-call role/person from
                                      approved directory\]

  Next action and due time            \[Action, owner, deadline\]

  Closure details                     \[Root cause if known, recovery,
                                      lessons and follow-up tasks\]
  -----------------------------------------------------------------------

## 9. Handover and Closure Requirements

Before handing over, the current owner must update the ticket with
verified facts and the investigation timeline; attach or reference
relevant logs and evidence using approved storage; list completed and
pending actions, risks and decisions needed; and confirm the receiving
analyst or team has acknowledged the handover.

Close an incident only when containment and recovery status have been
reviewed, required approvals are recorded, evidence is retained
according to policy, and follow-up actions have owners and due dates.

## 10. Exercise Note

The P1/P2 malware cases used in the preceding internship exercises were
synthetic training scenarios. They were not confirmed compromises of the
ASUS workstation or live Cynaris systems. This procedure is a proposed
SOC workflow for the exercise and must be reviewed against Cynaris
policy, actual on-call contacts and approved SLA commitments before
operational use.
