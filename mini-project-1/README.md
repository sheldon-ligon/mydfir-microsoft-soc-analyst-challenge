# Mini Project 1 — MyDFIR Microsoft SOC Analyst Challenge

In this project, I built my first Microsoft Sentinel workbook, created and validated a scheduled analytics rule for repeated failed logons, and used KQL to investigate Windows logon activity for the Day 7 challenge.

## Contents

| Section |
|---|
| [My First Microsoft Sentinel Dashboard](#my-first-microsoft-sentinel-dashboard) |
| [My First Microsoft Sentinel Analytics Rule](#my-first-microsoft-sentinel-analytics-rule) |
| [Day 7 Challenge](#day-7-challenge) |


## My First Microsoft Sentinel Dashboard

I built this workbook in the Microsoft Defender portal using data from
the Microsoft Sentinel Training Lab. I used KQL to filter Windows
Security Event ID `4625` and visualize failed logons in two ways:

**Figure 1. Sentinel workbook overview**  
The full dashboard shows log volume by table, failed logons by hour, and the five account values with the most failures.

![Full Microsoft Sentinel workbook](images/sentinel-workbook.png)

**Figure 2. Top five account values by failed logons**  
I used KQL to count Event ID `4625` records by account value, then displayed the five highest counts in a donut chart.

![Top five failed-logon account values and KQL](images/top-five-failed-logons-query.png)

**Figure 3. Failed logons by hour**  
I grouped Event ID `4625` records into one-hour intervals to see when failed logons were concentrated.

![Hourly failed-logon chart and KQL](images/hourly-failed-logons-query.png)

## My First Microsoft Sentinel Analytics Rule

I created `MyDFIR-Shell-FailedLogonAlert` to flag possible brute-force activity in the Sentinel training lab. The rule uses KQL to count failed Windows logons (Event ID `4625`) by account value.

**Figure 4. Rule query and schedule**  
The query returns account values with at least 1,000 failed logon records. Sentinel runs it every five minutes and checks the previous 24 hours.

![Analytics rule query and schedule](images/failed-logon-rule-query.png)

**Figure 5. Alert threshold and grouping**  
If the query returns at least one qualifying row, Sentinel groups the results from that run into a single alert. Alert suppression was off.

![Alert threshold and grouping settings](images/failed-logon-rule-settings.png)

**Figure 6. Detection validation**  
I verified that the rule generated alerts by finding `MyDFIR-Shell-FailedLogonAlert` in the Defender portal’s Cases view. The 24-hour lookback overlaps across runs, so the same failed logon records can contribute to multiple alerts.

![Failed-logon detection in the Defender Cases view](images/failed-logon-rule-cases.png)

## Day 7 Challenge

I reviewed seven days of Windows Security logs in Microsoft Sentinel. I used KQL to find which account values had the most failed logons and check whether any of those values appeared in successful logon records.

### Which accounts had the most failed logons?

I filtered for Event ID `4625` and counted the failed logon records
for each account value. I used **Last 7 days** in the Sentinel time
picker and sorted the results to see the five highest counts.

```kusto
SecurityEvent
| where EventID == 4625
| where isnotempty(Account)
| summarize FailedLogons = count() by Account
| top 5 by FailedLogons desc
```

`\ADMINISTRATOR` had the highest count, with **82,040 failed-logon
records** during the review window. The query grouped account values
as they appeared in the logs, so `\ADMINISTRATOR` and
`\administrator` appeared in separate rows.

**Figure 7. Top five account values by failed logons**

![KQL query and results for the top five account values by failed logons](images/day-7-top-five-failed-logons.png)

**Figure 8. Successful-logon check**

![Event ID 4624 query showing no matching successful logons in the seven-day window](images/day-7-successful-logon-check.png)

### Investigation and Findings

On December 6, 2026, at 20:04:27 UTC, `SOC-FW-RDP` recorded a failed
Windows logon (Event ID `4625`) for `\ADMINISTRATOR`. The source IP was
unavailable in the event I reviewed.

I reviewed seven days of Windows Security logs in Microsoft Sentinel.
My KQL query showed that `\ADMINISTRATOR` had the highest count, with
82,040 failed-logon records. I found no successful logons (Event ID
`4624`) that matched the account values I checked in the available logs
during that same period.

**Figure 9. Failed-logon event details**

![Event ID 4625 results showing which hosts recorded the failed logons](images/day-7-failed-logon-details.png)

### Recommendation

My recommendation is to review the computers that recorded the failed
logons and check the firewall and remote-access logs to see where the
attempts came from. If the attempts came through RDP from the public
internet, I recommend removing public access to RDP and allowing only
authorized administrators to connect through an approved VPN that
requires MFA.
