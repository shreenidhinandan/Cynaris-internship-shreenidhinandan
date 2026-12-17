# Insider Threat Triage Log

**Exercise:** Week 2, Day 3 --- Insider Threat Scenario\
**Host:** ASUS\
**Review date:** 13 November 2026\
**Primary Splunk index:** `windows_security`

## 1. Objective

Review available file-access and firewall records for unusual access
patterns, after-hours activity, possible large data transfers, and
simulated HR departure flags. Actual endpoint evidence is distinguished
from synthetic training data.

## 2. Data sources reviewed

-   Windows Security events in Splunk: `index=windows_security`,
    sourcetype `WinEventLog:Security`.
-   Windows Security Event ID 4663 generated during a controlled local
    file-audit test.
-   Firewall sample: `index=firewall`.
-   Fictional HR departure flags created for this exercise in
    `C:\Cynaris_Insider_Lab\simulated_hr_departure_flags.csv`.

## 3. Windows file-access investigation

Windows File System, File Share, and Detailed File Share auditing
policies were enabled. An auditing rule was configured on
`C:\Cynaris_Insider_Lab`.

Windows Event Viewer confirmed Event ID 4663 records, and Splunk
confirmed ingestion into `windows_security`.

**Observed events:** - Event ID: 4663 - Host: `ASUS` - Account:
`shreenidhinandan` - Object: `C:\Cynaris_Insider_Lab\test.txt` -
Process: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` -
Time range: 13 November 2026, 20:45:49--20:46:14 - Access types included
`ReadData`, `WriteData`, and `AppendData`. - Five events were visible in
Splunk.

These events were deliberately generated using harmless PowerShell
commands to create, read, and modify a test file. They are validation
events, not suspicious user activity.

**Splunk query:**

``` spl
index=windows_security sourcetype="WinEventLog:Security" EventCode=4663
| table _time host Account_Name Object_Name Process_Name Accesses
| sort -_time
```

## 4. After-hours access review

For this lab only, business hours were assumed to be 09:00--18:00. The
five controlled test events occurred around 20:45--20:46 and therefore
fell outside that assumed window.

**Splunk query:**

``` spl
index=windows_security sourcetype="WinEventLog:Security" EventCode=4663
| eval hour=tonumber(strftime(_time,"%H"))
| where hour<9 OR hour>=18
| table _time Account_Name Object_Name Process_Name Accesses
| sort -_time
```

**Assessment:** The query identified the five test events as after-hours
activity. Since they were intentionally generated as part of this lab,
they do not establish an actual insider threat. The 09:00--18:00 window
is an exercise assumption, not a verified company policy.

## 5. Large file transfer / exfiltration review

The inspected firewall sample contains timestamp, allow/deny action,
protocol, source and destination IP addresses, and source and
destination ports. It does not contain byte counts, transfer sizes, file
names, or upload/download volume fields.

**Assessment:** The supplied firewall data is insufficient to quantify
large transfers or confirm data exfiltration. No conclusion that
exfiltration occurred can be made from these records.

Some sample addresses use documentation-only ranges such as
`198.51.100.0/24` and `203.0.113.0/24`; they should not be treated as
real attacker addresses or geolocated.

## 6. Simulated HR departure cross-reference

A fictional HR dataset was created for the exercise:

  --------------------------------------------------------------------------
  Employee ID    Username       Department     Departure flag Departure date
  -------------- -------------- -------------- -------------- --------------
  EMP001         lab_user01     Finance        Yes            2026-11-15

  EMP002         lab_user02     IT             No             ---

  EMP003         lab_user03     HR             Yes            2026-11-20
  --------------------------------------------------------------------------

A separate synthetic activity list was correlated against the fictional
HR records:

  Username     Simulated activity      Time               HR departure flag
  ------------ ----------------------- ------------------ -------------------
  lab_user01   Simulated file access   2026-11-13 20:45   Yes
  lab_user02   Simulated file access   2026-11-13 14:00   No

**Assessment:** This demonstrates how an analyst can prioritize access
associated with an employee marked for departure. These activity rows
were manually constructed; they are not Windows or Splunk telemetry. The
actual Windows test events belong to `shreenidhinandan`, which does not
appear in the fictional HR dataset. Therefore, no real departing
employee was linked to the observed endpoint events.

## 7. Alert classification

  -----------------------------------------------------------------------
  Finding                 Classification          Rationale
  ----------------------- ----------------------- -----------------------
  Five Event ID 4663      Informational / Benign  Intentionally generated
  events on the lab test                          to validate auditing
  file                                            

  Events occurred outside Informational; review   After-hours timing is
  assumed business hours  context                 confirmed, but events
                                                  are controlled test
                                                  activity

  Large file transfer /   Undetermined            Firewall sample has no
  exfiltration                                    byte or transfer-size
                                                  fields

  `lab_user01` synthetic  Simulated               Both HR flag and
  access with departure   elevated-review         activity are fictional
  flag                    scenario                training data

  `lab_user02` synthetic  Simulated reference     Fictional comparison
  access without          scenario                record
  departure flag                                  
  -----------------------------------------------------------------------

## 8. Conclusion

Windows file auditing was successfully enabled and validated. Event ID
4663 was generated locally and ingested into Splunk under
`windows_security`. The after-hours search identified the same
controlled test events.

The available firewall logs do not provide enough information to
determine whether large file transfers occurred. The HR cross-reference
was demonstrated using fictional employee records and synthetic
activity, not real endpoint evidence.

**Overall result:** No confirmed malicious insider activity or data
exfiltration was identified in the evidence reviewed. A
production-quality investigation would require real file-access
telemetry, file-server/share logs, network byte-volume or proxy/DLP
records, and an authorized HR departure feed.

## 9. Evidence and limitations

-   Windows Event Viewer output showing Event ID 4663 for the lab test
    file.
-   Splunk results showing five Event ID 4663 events in
    `windows_security`.
-   Splunk after-hours query results showing the same five controlled
    test events.
-   Firewall raw-event sample showing connection metadata but no
    transfer-size fields.
-   PowerShell output verifying the fictional HR CSV and synthetic
    cross-reference.

This report separates actual local test telemetry from simulated HR and
activity records. No real malware, unauthorized access, or data
exfiltration was performed or established.
