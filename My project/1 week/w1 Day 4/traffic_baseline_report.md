# Traffic Baseline Report
## SOC Lab Monitoring Using Splunk

**Task:** Day 4 – Baseline: Normal vs. Anomalous Traffic  
**Tool Used:** Splunk Enterprise  
**Analysis Period:** October 29 – November 5, 2026  
**Log Source:** `main` index

---

## 1. Objective

The objective of this task was to study available log data, understand normal event patterns, identify unusual increases in activity, and establish preliminary thresholds for detecting possible security anomalies.

The analysis focused on:
- Calculating hourly average events for each log source.
- Identifying peak and low-activity periods.
- Detecting unusual increases in event volume.
- Investigating the top five unusual peaks.
- Defining preliminary thresholds for monitoring.

## 2. Log Source Coverage

The following log sources were examined using Splunk.

| Log Source | Total Events in Observed 7-Day Window | Observation |
|---|---:|---|
| Windows Security | 42,852 | Highest Windows event volume |
| Windows Application | 2,474 | Application and service events |
| Windows System | 17,519 | System and device-related events |
| Firewall | 13 | Limited sample data |
| Web Access | 12 | Limited sample data |

**Data limitation:** Although a seven-day search window was used, the available data does not cover a complete seven days for every source. Firewall and web access logs contain only a small number of sample events. Therefore, their statistical baselines cannot be considered reliable.

The analysis consistently used the `main` index to avoid double-counting events from overlapping indexes.

## 3. Hourly Traffic Baseline

Hourly event counts were calculated for Windows Security, Application, and System logs.

| Log Source | Average Events/Hour | Peak Events/Hour | Lowest Events/Hour | Standard Deviation |
|---|---:|---:|---:|---:|
| Windows Security | 1,530.43 | 9,230 | 12 | 1,726.95 |
| Windows Application | 82.47 | 242 | 2 | 71.92 |
| Windows System | 530.88 | 2,192 | 4 | 610.72 |
| Firewall | Insufficient data | 12 | 1 | Not calculated |
| Web Access | Insufficient data | 12 | 12 | Not calculated |

The average and standard deviation were calculated from active hourly buckets. Hours with zero events were not included in these calculations.

## 4. Peak and Off-Peak Analysis

### Windows Security
- The highest activity was recorded on October 29 at 18:30, with 9,230 events.
- Other busy periods occurred on November 1, 2, and 3.
- The highest peak was mainly caused by repeated EventCode 4907 events.
- The observed activity suggests varying event volumes throughout the day.

### Windows Application
- The highest activity was recorded on October 29 at 18:30, with 242 events.
- Another major peak occurred on November 2 at 10:30, with 221 events.
- Application state errors and VMware service messages contributed to these increases.

### Windows System
- The highest activity was recorded on November 3 at 11:30, with 2,192 events.
- Other high-volume periods occurred on November 2 and November 3.
- Repeated power-policy reset events contributed significantly to the peak.

### Firewall and Web Access
- Firewall logs had only 13 events across two active hourly periods.
- Web access logs had only 12 events in one active hourly period.
- The available data was insufficient to identify reliable peak and off-peak patterns.

## 5. Top Five Unusual Activity Peaks

The following five high-volume periods were selected for investigation.

| No. | Date and Time | Log Source | Event Count | Observation |
|---|---|---|---:|---|
| 1 | Oct 29, 18:30 | Windows Security | 9,230 | Large increase caused mainly by EventCode 4907 |
| 2 | Nov 3, 11:30 | Windows System | 2,192 | Repeated power-policy reset events |
| 3 | Oct 29, 18:30 | Windows Application | 242 | AppModel-State errors and VMware service activity |
| 4 | Nov 2, 10:30 | Windows Application | 221 | Repeated application state deletion errors |
| 5 | Nov 3, 10:30 | Windows System | 1,926 | High event volume; detailed investigation pending |

### Investigation Findings

**1. Windows Security – EventCode 4907**

- 7,279 events were recorded during the peak hour.
- The events were associated with `TiWorker.exe`.
- The process was running from a Windows WinSxS servicing directory.
- This activity is likely related to Windows servicing or update operations.
- No confirmed malicious activity was identified from the available evidence.

**2. Windows System – EventCode 12**

- 2,180 events were recorded during the peak hour.
- The source was `Microsoft-Windows-UserModePowerService`.
- The events showed repeated power-policy resets by `WUDFHost.exe`.
- This may be related to device, driver, or power-management activity.
- Further verification is required.

**3. Windows Application – October 29 Peak**

- 58 events came from Microsoft-Windows-AppModel-State.
- 54 events came from the VMware `vmauthd` service.
- The VMware messages included service startup and log initialization activity.
- The AppModel-State events included application state errors.
- These appear to be operational events rather than confirmed security incidents.

**4. Windows Application – November 2 Peak**

- 136 events came from Microsoft-Windows-AppModel-State.
- 82 events involved `DeleteStateContainer` failures.
- The errors occurred in four short bursts.
- This indicates unusual application activity that may require troubleshooting.
- No direct evidence of an attack was identified.

**5. Windows System – November 3 at 10:30**

- A total of 1,926 events were recorded.
- This was one of the busiest System log periods.
- Detailed event-level investigation was not completed.
- It remains a high-volume period requiring further review.

## 6. Preliminary Anomaly Thresholds

A preliminary threshold was calculated using:

**Threshold = Hourly Average + (2 × Standard Deviation)**

| Log Source | Hourly Average | Standard Deviation | Preliminary Threshold |
|---|---:|---:|---:|
| Windows Security | 1,530.43 | 1,726.95 | 4,984 events/hour |
| Windows Application | 82.47 | 71.92 | 226 events/hour |
| Windows System | 530.88 | 610.72 | 1,752 events/hour |

These thresholds help identify unusually high event volumes.

The Security peak of 9,230 and System peak of 2,192 exceeded their preliminary thresholds. The Application peak of 242 also slightly exceeded its threshold.

No statistical thresholds were created for Firewall and Web Access because their sample sizes were too small.

**Note:** These are exploratory thresholds based on incomplete data. They should be reviewed and adjusted after collecting more logs over a longer period.

## 7. Peak and Off-Peak Patterns

The observed data showed:
- Windows Security activity had several high-volume periods during daytime and evening hours.
- Windows Application activity increased during certain application and service operations.
- Windows System activity showed significant peaks on November 2 and 3.
- Firewall and Web Access data was too limited to establish reliable patterns.

The available time coverage is insufficient to confirm a stable daily or weekly traffic pattern.

## 8. Recommendations

1. Collect logs continuously for at least seven complete days.
2. Increase Firewall and Web Access log collection.
3. Monitor repeated failed logins and suspicious account activity.
4. Investigate unusually high event volumes.
5. Review Windows servicing and application errors to distinguish normal activity from suspicious behaviour.
6. Adjust anomaly thresholds after collecting more baseline data.
7. Avoid treating every increase in event volume as a confirmed attack.

## 9. Conclusion

This task helped establish an initial understanding of normal and unusual log activity using Splunk.

Hourly averages, peak event counts, and preliminary anomaly thresholds were calculated for Windows Security, Application, and System logs. Five unusual activity peaks were identified and reviewed.

Most investigated peaks appeared to be related to Windows servicing, VMware service activity, application errors, or power management. No confirmed security incident was established from the available evidence.

Firewall and Web Access logs require more data before reliable baselines can be created.

Overall, this exercise provided practical experience in log analysis, traffic monitoring, anomaly identification, and basic SOC investigation using Splunk.

---

**Project:** SOC Lab Monitoring Using Splunk  
**Task:** Day 4 – Traffic Baseline Analysis  
**Status:** Initial baseline analysis completed; additional data collection and validation recommended.