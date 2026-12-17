# Brute-Force / Credential Attack Triage Log

**Project:** Cynaris SOC Analyst Internship — Week 2, Day 2  
**Analyst:** Shreenidhi Nandana  
**Host:** ASUS  
**Search window:** Last 30 days in Splunk  
**Status:** Initial triage completed

## 1. Objective
Review Windows authentication events for repeated failures, source IPs, targeted accounts, geographic origin, and successful logons after failures.

## 2. Evidence and Scope
- Splunk index: `windows_security`
- Event ID 4625: failed logon
- Event ID 4771: Kerberos pre-authentication failure
- Event ID 4624: successful logon
- Raw Windows Security event records from Splunk

## 3. SPL Queries Used

### Failed logons by event type
```spl
index=windows_security (EventCode=4625 OR EventCode=4771)
| stats count by EventCode host
| sort - count
```

### Extract source IP and target account
```spl
index=windows_security EventCode=4625
| rex field=_raw "Source Network Address:\s+(?<src_ip>[^\r\n]+)"
| rex field=_raw "Account For Which Logon Failed:[\s\S]*?Account Name:\s+(?<target_user>[^\r\n]+)"
| stats count by src_ip target_user
| sort - count
```

### Successful logons for target account
```spl
index=windows_security EventCode=4624
| rex field=_raw "New Logon:[\s\S]*?Account Name:\s+(?<target_user>[^\r\n]+)"
| rex field=_raw "Source Network Address:\s+(?<src_ip>[^\r\n]+)"
| search target_user="shreenidhinandan"
| table _time host target_user src_ip
| sort -_time
```

### Source IPs with more than 10 failures
```spl
index=windows_security EventCode=4625
| rex field=_raw "Source Network Address:\s+(?<src_ip>[^\r\n]+)"
| stats count by src_ip
| where count > 10
| sort - count
```

### Raw failed logon records
```spl
index=windows_security EventCode=4625
| table _time host _raw
| sort -_time
```

### Kerberos failures
```spl
index=windows_security EventCode=4771
| stats count by host
```

## 4. Findings

### Event ID 4625 — Failed logons
Two failed logon events were found on host `ASUS`:

| Timestamp | Account | Source IP |
|---|---|---|
| 2026-11-12 13:36:57.835 | `shreenidhinandan` | `127.0.0.1` |
| 2026-11-12 13:58:19.718 | `shreenidhinandan` | `127.0.0.1` |

Both records identify the same account and loopback source address.

### Raw event details
| Field | Observed value |
|---|---|
| Host | ASUS |
| Target account | `shreenidhinandan` |
| Account domain | ASUS |
| Source address | `127.0.0.1` |
| Source port | 0 |
| Logon type | 2 — Interactive |
| Caller process | `C:\Windows\System32\svchost.exe` |
| Failure reason | Unknown user name or bad password |
| Status | `0xC000006D` |
| Substatus | `0xC000006A` |
| Logon process | User32 |
| Authentication package | Negotiate |

The substatus is consistent with an incorrect password. The loopback address indicates a local-origin event, not an identified external source.

### Threshold analysis
The query for IPs with more than 10 failed logons returned no results.

**Finding:** No source IP exceeded the threshold in the available search results.

### Event ID 4771 — Kerberos failures
The search returned no results for the selected index and time range.

**Finding:** No Event ID 4771 records were found in the searched data. This does not prove that Kerberos failures never occurred.

### Event ID 4624 — Successful logons
Successful logon records for `shreenidhinandan` on host `ASUS` were returned with source address `127.0.0.1`. Supplied timestamps on 2026-11-13 included:

- 14:08:21
- 14:31:51
- 14:42:43
- 15:01:25
- 15:30:54

Each timestamp appeared twice in the supplied results. These may be separate records or duplicate-looking events; unique logons should not be counted without checking event record IDs.

The failed events occurred on 2026-11-12 and the listed successful events on 2026-11-13.

**Finding:** Successful logons were observed on the following day, but the available evidence does not establish that they were directly caused by or a continuation of the earlier failures.

## 5. Geographic Investigation
The only extracted failed-logon source IP was `127.0.0.1`.
- It is the IPv4 loopback address.
- It is not a public routable attacker IP.
- Public IP geolocation is not applicable.
- No external attacker location was identified.

## 6. Triage Summary

| Investigation item | Result |
|---|---|
| Event ID 4625 | 2 events |
| Event ID 4771 | No events found |
| Target account | `shreenidhinandan` |
| Source IP | `127.0.0.1` |
| IPs with more than 10 failures | None |
| Event ID 4624 | Successful logons found |
| External attacker IP | Not identified |
| Geographic location | Not applicable — loopback |
| Confirmed brute-force attack | Not established |

## 7. Assessment and Recommended Actions
**Initial assessment:** Available telemetry does not establish an external brute-force or credential attack. It shows two local interactive failed logons for one account, followed by successful logon records on the next day.

Recommended follow-up:
1. Investigate the local process/service associated with `svchost.exe` to understand why the failed interactive logons occurred.
2. Correlate Event IDs 4625 and 4624 using timestamps, logon IDs, source addresses, and event record IDs before concluding that a successful login followed a specific failure sequence.
3. Confirm Windows Security auditing and Splunk ingestion cover the relevant authentication sources.
4. If remote authentication is in scope, collect and review relevant network logon events and source IP details.
5. Do not label `127.0.0.1` as an external attacker or assign it a geographic location.

## 8. Limitations
- Findings are limited to events available in `windows_security` and the selected Last 30 days window.
- No Event ID 4771 records were returned.
- No source IP exceeded 10 failed attempts.
- The only extracted failed-logon source address was localhost.
- Successful logons were observed the following day; direct causal correlation was not demonstrated.
- Duplicate-looking successful-logon rows require event record ID validation.
- No external attacker IP or geographic origin was identified.

## 9. Conclusion
The review identified two failed interactive logons (Event ID 4625) for `shreenidhinandan` on `ASUS`, both from `127.0.0.1`. No Event ID 4771 events were found, and no source IP exceeded 10 failures. Successful Event ID 4624 records were present on the following day, but the evidence does not establish a direct relationship to the earlier failures. An external brute-force attack is **not confirmed** based on the available telemetry. Further local authentication and process investigation is recommended.
