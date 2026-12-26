# MyDFIR Microsoft SOC Analyst Challenge Portfolio

## Purpose

I’m building this portfolio to document my hands-on SOC practice and show how I use Microsoft security tools to analyze logs, build detections, and explain what the evidence supports.

## Challenge Overview

The MyDFIR 30-Day Microsoft SOC Analyst Challenge covers Microsoft Sentinel, Defender for Endpoint, Defender for Office 365, and Microsoft Entra ID. The exercises focus on skills such as log analysis, alert triage, and incident investigation.

## Mini Projects

### [Mini Project 1](mini-project-1/README.md)

- **Dashboard** — I built a Microsoft Sentinel workbook to see when failed Windows logons were concentrated and which account values had the most failures.
- **Detection** — I created a scheduled analytics rule for repeated failed logons and verified that it generated alerts in the Microsoft Defender portal.
- **Day 7 Challenge** — I used KQL to review seven days of Windows Security logs, check for matching successful logons, and document my findings and recommendation.

### [Mini Project 2](mini-project-2/README.md)

- **Policy Configuration** — I configured Safe Links and anti-phishing policies in Microsoft Defender for Office 365 and documented the settings I used in my lab.
- **Scenario 1 — Email Quarantined** — I reviewed a simulated phishing email in Defender and confirmed that the default anti-spam policy blocked delivery and quarantined it as High Confidence Phish.
- **Scenario 2 — Email Delivered and Link Clicked** — I used Defender Explorer to match an allowed click to the delivered email using its Network Message ID. The link led to a benign example page used for the simulation.
