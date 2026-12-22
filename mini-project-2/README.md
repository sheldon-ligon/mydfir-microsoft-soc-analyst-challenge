# Mini Project 2 — MyDFIR Microsoft SOC Analyst Challenge
In this mini project we simulate a suspicious email, the we walk through on how our created safe links policy and anti-phishing policy respond to this email. As well as how we walk through as how a  SOC analyst would investigate and respond.

## Scenario 1 — Simulated Phishing Email Quarantined

### Findings

- Time received - December 19, 2026, at 14:48:33 UTC 
- Recipient - `robertm@cybrnoypi.onmicrosoft.com` 
- Sender - `mydfir-challenge-sl[@]proton[.]me` |
- Subject - Banking Details URGENT 
- Delivery action - Blocked 
- Delivery location - Quarantine 
- Quarantine reason - High Confidence Phish 
- Policy - anti-spam policy 
- Detection technology - Advanced filter 

### Investigation

Upon checking **Alerts > Explorer**, I found an email titled **Banking Details URGENT** sent by `mydfir-challenge-sl[@]proton[.]me` to `robertm@cybrnoypi.onmicrosoft.com`. Defender received the email on December 19, 2026, at 14:48:33 UTC. Defender classified it as **High Confidence Phish**, and the default anti-spam policy blocked delivery and sent it to quarantine before it reached the recipient’s inbox.

The email used an urgent request to change financial information and was signed “IT Team” to make it look internal. It asked the recipient to click a link labeled **LINK**, which pointed to `hxxps://example[.]com`. The link was benign and used for the simulation. In a real phishing email, a similar request could lead the recipient to a page that asks for sensitive information or credentials.

### 5 Ws and How

- **WHO** — `mydfir-challenge-sl[@]proton[.]me` sent the email to `robertm@cybrnoypi.onmicrosoft.com`.
- **WHAT** — Defender detected **Banking Details URGENT** as **High Confidence Phish**. The email was blocked and quarantined.
- **WHEN** — Defender received the message on December 19, 2026, at **14:48:33 UTC**.
- **WHERE** — The inbound email was held in Microsoft Defender Quarantine after the default anti-spam policy blocked it before it reached the recipient’s inbox in the `cybrnoypi.onmicrosoft.com` domain.
- **WHY** — The urgent request appeared intended to pressure the recipient into clicking the link. The “IT Team” signature made the message look like it came from inside the organization.
- **HOW** — The sender included a link labeled **LINK** in the message body and used an urgent request about financial information to encourage the recipient to click.

### Recommendations

1. Notifying the recipient about the situation and providing some phishing awareness training on how to respond if this type of email reaches their inbox. 

2. Verify any email involving a request from the IT team, with the IT team through a trusted channel the legitimacy of the email, and report the suspicious email.

3. Adding all the found email address connected to the sender to the block list.
  

### Screenshots

**Figure 1. Detected a quarantined email showed on the email list under Alert > Explorer**  
The list shows the detail of an email received and quarantined with a threat type Phish.

![Explorer Email list](images/mini-project-2-ss01.png)

**Figure 2. Quarantined Email Details under Review > Explorer**  
The list shows the details of the quarantined email.

![Explorer Email list](images/mini-project-2-ss02.png)
<!-- Add the email preview showing the urgent request, link label, and IT Team signature. -->

<!-- Add the Defender quarantine details showing the verdict, policy, and delivery action. -->
