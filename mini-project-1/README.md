# Mini Project 1 — MyDFIR Microsoft SOC Analyst Challenge

In this project, I built my first Microsoft Sentinel workbook, created and validated a scheduled analytics rule for repeated failed logons, and used KQL to investigate Windows logon activity for the Day 7 challenge.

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
