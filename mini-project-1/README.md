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
