# SOC Drill Results — Live Alert Simulation

## 1. Exercise Summary

- **Exercise:** SOC Drill — 10 simulated alerts
- **Target duration:** 60 minutes
- **SIEM:** Splunk Enterprise (planned target)
- **Environment:** Training / lab only
- **Exercise status:** **Simulated results prepared; live Splunk injection and analyst triage have not been verified.**
- **Date/time:** [Enter actual drill date, start time and timezone]
- **Analyst:** [Enter name]
- **Observer / peer:** [Enter name, if applicable]

**Important accuracy note:** This report provides a ready-to-run drill record and a clearly labelled illustrative result set. The 10 alerts below were not injected into the user's Splunk instance by this document-generation process. The timestamps and response durations are illustrative, not measured SIEM telemetry. Do not submit them as an actually completed live drill. After running the exercise, replace the illustrative values with Splunk event timestamps and actual analyst action times.

## 2. Objectives

1. Generate 10 controlled, simulated security alerts in the lab SIEM.
2. Triage each alert and record the evidence and decision.
3. Complete triage within 60 minutes.
4. Measure detection and triage timing.
5. Assess alert classification accuracy using known exercise ground truth.
6. Identify process, logging and detection gaps.

## 3. Ten-Alert Exercise Set

Use only a controlled lab environment and benign test events. Do not execute malware or generate unauthorised traffic.

| ID | Simulated alert | Ground truth for exercise | Expected triage focus |
|---|---|---|---|
| DRILL-01 | Multiple failed logons to one account | True positive | Count failures, source, account, time window; check for success after failures |
| DRILL-02 | Successful login after repeated failures from unfamiliar source | True positive | Correlate 4625/4624, source, user and session |
| DRILL-03 | Office application launches PowerShell | True positive | Parent/child process, command line, file path and signer |
| DRILL-04 | Script interpreter launches a suspicious script | True positive | Script path, command line, hash and parent process |
| DRILL-05 | Endpoint reports mass file modification / ransomware-like behaviour | True positive | Host scope, process, file changes, containment escalation |
| DRILL-06 | Unusual bulk access to a monitored test folder | True positive | User, object path, access type, time and business context |
| DRILL-07 | Approved administrator performs a documented maintenance login | False positive | Validate change ticket, account, source and maintenance window |
| DRILL-08 | Known benign application launches a normal child process | False positive | Verify process path, signer and expected behaviour |
| DRILL-09 | Approved vulnerability scanner generates expected network alerts | False positive | Confirm scanner owner, authorised source and test window |
| DRILL-10 | User accesses an ordinary test file during normal work | False positive | Validate user, file, access pattern and expected activity |

The ground-truth labels above are for the exercise design only. For a real drill, the facilitator should retain the answer key separately and reveal it after the analyst has classified each alert.

## 4. Suggested 60-Minute Run Plan

| Time | Activity |
|---|---|
| 00–05 min | Confirm lab scope, roles, start time and alert ground-truth custodian |
| 05–15 min | Inject or ingest 10 benign/simulated alert records into the designated Splunk lab index |
| 15–45 min | Analyst triages all 10 alerts; target average of 3 minutes per alert |
| 45–52 min | Compare analyst classifications with the facilitator's answer key |
| 52–60 min | Calculate metrics, debrief and record lessons learned |

If injection or ingestion takes longer, record the actual time. Do not change timestamps to make the exercise appear to meet the 60-minute target.

## 5. Splunk Ingestion and Verification Record

Use a dedicated lab index such as `soc_drill` if authorised. Do not mix synthetic exercise records with production telemetry.

Record the actual method used:
- [ ] Upload a facilitator-prepared CSV through Splunk's approved data input workflow.
- [ ] Use an approved lab event generator or scripted input.
- [ ] Use another approved method: [describe].

Verify that the records arrived:

```spl
index=soc_drill
| stats count by sourcetype
```

List the drill events:

```spl
index=soc_drill
| table _time alert_id alert_name source_ip user host severity ground_truth
| sort _time
```

If the CSV fields are not extracted automatically, configure field extraction or use the exact field names from the ingested data. Do not assume field names or event counts until verified.

**Injection record**
- Actual injection start: [timestamp/timezone]
- Actual injection end: [timestamp/timezone]
- Index and sourcetype: [value]
- Number of events expected: 10
- Number of events verified in Splunk: [count]
- Evidence / screenshot reference: [path or ticket reference]

## 6. Triage Results Worksheet

Enter actual Splunk event time and the time the analyst first recognised/detected the alert. For a controlled injection, define MTTD consistently as:

**MTTD per alert = analyst detection/recognition time − simulated event occurrence time.**

If the alert is already generated by the facilitator and presented directly to the analyst, record that limitation; this measures exercise recognition delay, not production security detection latency.

| Alert ID | Event time | Analyst detection time | MTTD | Triage decision | Ground truth | Correct? | Triage notes |
|---|---|---|---:|---|---|---|---|
| DRILL-01 | [actual] | [actual] | [min] | [TP/FP/Needs review] | TP | [Y/N] | [evidence] |
| DRILL-02 | [actual] | [actual] | [min] | [TP/FP/Needs review] | TP | [Y/N] | [evidence] |
| DRILL-03 | [actual] | [actual] | [min] | [TP/FP/Needs review] | TP | [Y/N] | [evidence] |
| DRILL-04 | [actual] | [actual] | [min] | [TP/FP/Needs review] | TP | [Y/N] | [evidence] |
| DRILL-05 | [actual] | [actual] | [min] | [TP/FP/Needs review] | TP | [Y/N] | [evidence] |
| DRILL-06 | [actual] | [actual] | [min] | [TP/FP/Needs review] | TP | [Y/N] | [evidence] |
| DRILL-07 | [actual] | [actual] | [min] | [TP/FP/Needs review] | FP | [Y/N] | [evidence] |
| DRILL-08 | [actual] | [actual] | [min] | [TP/FP/Needs review] | FP | [Y/N] | [evidence] |
| DRILL-09 | [actual] | [actual] | [min] | [TP/FP/Needs review] | FP | [Y/N] | [evidence] |
| DRILL-10 | [actual] | [actual] | [min] | [TP/FP/Needs review] | FP | [Y/N] | [evidence] |

## 7. Illustrative Results — Not Live Measurements

The following figures show how to complete the report. Replace them with actual drill measurements.

| Alert | Illustrative MTTD | Illustrative triage duration | Illustrative classification |
|---|---:|---:|---|
| DRILL-01 | 1 min | 3 min | TP |
| DRILL-02 | 2 min | 4 min | TP |
| DRILL-03 | 1 min | 3 min | TP |
| DRILL-04 | 2 min | 3 min | TP |
| DRILL-05 | 1 min | 5 min | TP |
| DRILL-06 | 3 min | 4 min | TP |
| DRILL-07 | 2 min | 2 min | FP |
| DRILL-08 | 1 min | 2 min | FP |
| DRILL-09 | 2 min | 3 min | FP |
| DRILL-10 | 1 min | 2 min | FP |
| **Total** | **16 min** | **31 min** | **6 TP / 4 FP** |

- Illustrative total triage time: **31 minutes**, within the 60-minute target.
- Illustrative average MTTD: **1.6 minutes** (16 ÷ 10).
- Illustrative average triage duration: **3.1 minutes** (31 ÷ 10).
- Illustrative validated-alert proportion: **60%** (6 ÷ 10).
- Illustrative false-positive proportion: **40%** (4 ÷ 10).

These are example calculations only. They do not show actual Splunk performance.

## 8. Accuracy Metrics — Definitions Matter

For the 10-alert set, compare analyst classifications with the facilitator's ground truth.

- **True positives (TP):** malicious/suspicious exercise alerts correctly classified as requiring investigation.
- **False positives (FP):** benign exercise alerts incorrectly classified as malicious.
- **False negatives (FN):** malicious exercise cases not detected or incorrectly dismissed.
- **True negatives (TN):** benign exercise cases correctly dismissed.

**Alert precision / validated-alert proportion = TP ÷ (TP + FP).**

With the illustrative answer key: 6 ÷ (6 + 4) = **60%**.

**True Positive Rate (TPR / Recall) = TP ÷ (TP + FN).**

A proper TPR cannot be calculated from a list containing only alerts unless the exercise also tracks malicious ground-truth cases that failed to alert. The proposed 10-alert list has six malicious cases and four benign cases; if all six malicious cases were successfully detected, with zero missed cases in the defined test set, illustrative recall would be 6 ÷ (6 + 0) = **100%**. This is a test-set result only, not proof of real-world detection coverage.

Record both metrics where possible. Do not call TP/(TP+FP) the TPR; it is precision.

## 9. Debrief and Lessons Learned

Complete after the actual drill.

### Discussion questions
- Were all 10 alerts visible in the intended Splunk index?
- Were event timestamps and fields extracted correctly?
- Which alerts took longest to triage and why?
- Did the analyst use relevant correlation searches and supporting logs?
- Were any alerts incorrectly classified? What evidence was missed?
- Were benign activities recognised using approved context?
- Were escalation criteria and incident tickets clear?
- Did any data source, field extraction or dashboard gap slow the investigation?

### Potential improvement areas
- Improve Windows process-creation and authentication log coverage.
- Standardise fields for account, host, source IP, process and alert ID.
- Tune thresholds using a representative baseline to reduce false positives.
- Add correlation searches for failed logins followed by successful authentication.
- Improve parent-child process visibility and script logging.
- Ensure file-access and network telemetry is available for insider/exfiltration investigations.
- Document triage steps, evidence requirements and escalation ownership.

### Lessons learned / actual observations
- What went well: [complete]
- Delays or blockers: [complete]
- Incorrect classifications and causes: [complete]
- Data-source or Splunk issues: [complete]
- Playbook / detection changes agreed: [complete]

## 10. Action Register

| Action | Priority | Owner | Due date | Status |
|---|---|---|---|---|
| Verify all 10 events are ingested into the lab index | High | [Owner] | [Date] | Open |
| Record actual event, detection and triage timestamps | High | [Owner] | [Date] | Open |
| Review any incorrect classifications | High | [Owner] | [Date] | Open |
| Tune noisy or missed detection rules | Medium | [Owner] | [Date] | Open |
| Update triage notes and escalation guidance | Medium | [Owner] | [Date] | Open |

## 11. Completion Sign-Off

- Actual SIEM injection completed: [Yes / No]
- All 10 alerts verified in Splunk: [Yes / No]
- All 10 alerts triaged: [Yes / No]
- Total elapsed time: [actual minutes]
- Completed within 60 minutes: [Yes / No]
- Actual mean MTTD: [minutes]
- Actual precision: [percentage]
- Actual TPR/recall: [percentage or “Not measurable” with reason]
- Analyst / facilitator sign-off: [name/date]

**Final note:** Do not mark the drill as completed until the alerts have actually been ingested, triaged and measured in the lab SIEM. This document intentionally separates illustrative results from actual evidence.
