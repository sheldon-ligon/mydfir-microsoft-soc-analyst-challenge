## My First Microsoft Sentinel Dashboard

I built this workbook in the Microsoft Defender portal using data from
the Microsoft Sentinel Training Lab. I used KQL to filter Windows
Security Event ID `4625` and visualize failed logons in two ways:

- **Failed logons by hour** — Shows when failed logons were concentrated
  so I can narrow the time window for an investigation.
- **Top five account values by failed logons** — Shows which account
  values had the most failures so I can decide where to start reviewing
  individual events.

![My Microsoft Sentinel workbook](images/sentinel-workbook.png)
