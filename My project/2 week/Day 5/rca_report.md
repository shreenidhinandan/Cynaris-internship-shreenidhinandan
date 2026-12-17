# Root Cause Analysis Report

**Project:** Cynaris SOC Analyst Internship --- Week 2\
**Exercise:** Root Cause Analysis (5 Whys)\
**Prepared:** 14 November 2026\
**Scope:** Two simulated P2 malware incidents from the Week 2 malware
triage exercise

## 1. Scope and evidence note

This report analyses two alerts classified as **True Positive
(simulated)** in the supplied malware triage results:

-   **MAL-001:** Microsoft Word launched PowerShell; simulated hash
    match `Sim_Malware_A`.
-   **MAL-002:** Outlook launched Windows Script Host (`wscript.exe`) to
    run `invoice.js`; simulated hash match `Sim_Malware_B`.

These are confirmed only within the fictional training scenario. They
were not observed on the analyst's ASUS laptop or in Splunk, and no
malware was executed. The available source material does not establish
the actual initial-access method, user action, control failures, or
underlying organisational root cause. Therefore, the 5-Whys chains below
are **scenario-based hypotheses for training**, not verified forensic
conclusions.

## 2. Incident 1 --- MAL-001: Word launched PowerShell

**Priority / severity:** P2 / High\
**Classification:** True Positive (simulated)\
**Affected asset / user:** `LAB-WIN-01` / `lab_user`\
**Observed scenario details:** `winword.exe` → `powershell.exe`; command
line `powershell.exe -File update.ps1`; supplied path
`C:\Users\lab_user\AppData\Temp\update.exe`; simulated hash match
`Sim_Malware_A` (Downloader).

### 5 Whys

1.  **Why was the alert raised?** Word launched PowerShell to run a
    script, an unusual execution chain that can be abused to download or
    execute additional files.
2.  **Why could a document launch a script interpreter?** The scenario
    implies that document-originated content or an associated action
    initiated script execution; the exact trigger is not provided.
3.  **Why was the script able to run?** The scenario does not provide
    evidence of an application-control rule, macro restriction, or
    script execution policy blocking it.
4.  **Why might preventive controls not have stopped it?** A possible
    gap is insufficient restriction or monitoring of
    Office-to-script-interpreter behaviour; this is a hypothesis
    requiring validation.
5.  **Why would this gap exist?** The training evidence does not
    describe the organisation's security policy, control ownership, or
    review process, so an organisational root cause cannot be confirmed.

**Provisional root-cause statement:** The simulated incident
demonstrates a potentially unsafe Office-to-PowerShell execution path.
The actual delivery mechanism and failed or missing control are not
established by the available evidence.

### Contributing factors

-   Office application spawning a script interpreter.
-   Script execution from a user-writable temporary path in the supplied
    scenario.
-   No supplied evidence of application-control enforcement or alert
    blocking.
-   Data-quality inconsistency: supplied path ends in `update.exe`,
    while the command identifies PowerShell running `update.ps1`.
    Confirm which file the simulated hash refers to.

### Corrective actions

**Technical** - Restrict or tightly control Office applications
launching PowerShell and other script interpreters using application
control / attack-surface-reduction policies, after compatibility
testing. - Enable and centrally monitor PowerShell logging and
process-creation telemetry. - Apply appropriate macro and
internet-originated document protections. - Alert on
Office-to-PowerShell chains and script execution from user-writable
temporary directories. - Validate the executable/script path and hash
relationship before relying on the IOC.

**Process** - Establish an owner for Office, PowerShell, and
application-control policy reviews. - Define a response playbook for
suspicious Office-to-script-interpreter activity. - Train users to avoid
enabling unexpected document content or running scripts received through
untrusted sources.

## 3. Incident 2 --- MAL-002: Outlook launched Windows Script Host

**Priority / severity:** P2 / High\
**Classification:** True Positive (simulated)\
**Affected asset / user:** `LAB-WIN-01` / `lab_user`\
**Observed scenario details:** `outlook.exe` → `wscript.exe`; file
`invoice.js`; command `wscript.exe invoice.js`; simulated hash match
`Sim_Malware_B` (Trojan).

### 5 Whys

1.  **Why was the alert raised?** Outlook launched Windows Script Host
    to execute `invoice.js`.
2.  **Why was a script executed from an email-related workflow?** The
    scenario suggests an email attachment, link, or downloaded file may
    have led to script execution; the originating email is not included
    in the evidence.
3.  **Why could the script execute?** The scenario contains no evidence
    that attachment controls, script restrictions, or endpoint
    protection blocked the execution.
4.  **Why might the controls not have prevented it?** Possible gaps
    include insufficient blocking of risky script attachments or
    insufficient restriction of Windows Script Host; these require
    validation.
5.  **Why might those gaps remain?** The source material does not
    describe email-security policy, exception management, or control
    testing, so the organisational reason cannot be determined.

**Provisional root-cause statement:** The simulated incident
demonstrates execution of a JavaScript file through Windows Script Host
following an Outlook-associated process chain. The email delivery path
and the specific preventive control gap are not established.

### Contributing factors

-   Outlook spawning Windows Script Host.
-   Script file named `invoice.js`, which may appear document-related to
    a recipient.
-   No originating email, attachment metadata, URL, or message trace
    supplied.
-   No evidence supplied about email filtering, attachment sandboxing,
    or endpoint prevention.

### Corrective actions

**Technical** - Block or restrict unnecessary Windows Script Host usage
through centrally managed application-control policy, with documented
exceptions. - Configure email security controls to inspect or block
risky script attachments and suspicious links. - Use attachment
sandboxing or detonation where available. - Monitor email client →
script interpreter process chains and script execution. - Preserve and
inspect message trace, attachment, URL, file hash, and endpoint
telemetry during a real investigation.

**Process** - Maintain an email-borne malware response playbook covering
message search, quarantine/removal, endpoint review, and user
notification. - Provide regular phishing-awareness training focused on
unexpected invoices and attachments. - Review email-security exceptions
and test controls periodically.

## 4. Technical and process gaps identified

  ------------------------------------------------------------------------------
  Area                    Gap or uncertainty in the   Recommended improvement
                          exercise evidence           
  ----------------------- --------------------------- --------------------------
  Endpoint execution      No evidence supplied that   Deploy and test
  control                 Office/script-interpreter   application-control /
                          execution was restricted    attack-surface-reduction
                                                      policies

  Script visibility       No script-block or detailed Enable central PowerShell
                          PowerShell telemetry        logging and correlate it
                          included in the simulated   with process events
                          alerts                      

  Email security          Originating message and     Retain message trace and
                          attachment/link evidence    inspect/quarantine
                          unavailable for MAL-002     suspicious attachments and
                                                      URLs

  Detection               Process chains are present  Create and tune detections
                          in the scenario, but no     for Office/Outlook
                          detection-rule details are  spawning script
                          supplied                    interpreters

  IOC quality             MAL-001 file path and       Validate the exact file
                          command refer to different  associated with each hash
                          file extensions             before escalation

  Governance              Control owners, policies,   Assign control owners and
                          and review records are not  schedule periodic policy
                          included                    and detection reviews
  ------------------------------------------------------------------------------

## 5. Prioritised corrective-action plan

  -----------------------------------------------------------------------
  Priority                Action                  Suggested owner (mock)
  ----------------------- ----------------------- -----------------------
  High                    Validate MAL-001        SOC Analyst L2
                          path/hash inconsistency 
                          and MAL-002 originating 
                          email/script evidence   

  High                    Implement and test      Endpoint Security Team
                          restrictions on         
                          Office/Outlook          
                          launching script        
                          interpreters            

  High                    Review email            Email Security Team
                          attachment/link         
                          protection and Windows  
                          Script Host policy      

  Medium                  Enable and centralise   SIEM Engineering Team
                          PowerShell/script       
                          execution telemetry     

  Medium                  Create process-chain    SOC Detection
                          detections and response Engineering
                          playbooks               

  Medium                  Conduct user awareness  Security Awareness /
                          and periodic control    GRC
                          testing                 
  -----------------------------------------------------------------------

## 6. Conclusion

MAL-001 and MAL-002 are the two P2 alerts classified as simulated true
positives in the training triage. Both demonstrate suspicious execution
chains involving user-facing Microsoft applications and script
interpreters. The 5-Whys analysis identifies plausible technical and
process improvement areas, but the available exercise data does not
prove the initial delivery mechanism or a specific organisational root
cause.

The recommended focus is to restrict risky application-to-script
execution, improve email and endpoint telemetry, strengthen detections,
validate indicators, and formalise response ownership. These
recommendations are training outputs and should be validated against
real environment evidence before being treated as production root-cause
findings.
