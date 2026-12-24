# Mini Project 2 — MyDFIR Microsoft SOC Analyst Challenge
In this mini project we simulate a suspicious email and walk through how the Safe Links and anti-phishing policies respond to it. 
This write-up focuses on the investigation portion of the project and how a SOC Analyst would investigate and respond to the email using Microsoft Defender.

## Contents

| Section |
|---|
| [Scenario - Simulated Phishing Email Quarantined](#scenario-1-simulated-phishing-email-quarantined) |
| [My First Microsoft Sentinel Analytics Rule]() |
|  |

## Scenario 1 Simulated Phishing Email Quarantined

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

**Figure 1. Quarantined email in Alerts > Explorer**  
The email list shows the message with a threat type of **Phish** and a delivery location of **Quarantine**.

![Explorer email list showing the quarantined message](images/mini-project-2-ss01.png)

**Figure 2. Quarantined email in Review > Quarantine**  
The quarantine list shows the email with **High Confidence Phish** as the quarantine reason.

![Quarantine list showing the message and quarantine reason](images/mini-project-2-ss02.png)

**Figure 3. Email content**  
The email asks for an urgent change to financial information, includes a link labeled **LINK**, and is signed “IT Team.”

![Email preview showing the urgent request and link](images/mini-project-2-ss03.png)

**Figure 4. Quarantine and delivery details**  
The details show that the **Default anti-spam policy** blocked delivery and that both the original and latest delivery locations were **Quarantine**.

![Quarantine and delivery details showing the policy and blocked delivery](images/mini-project-2-ss04.png)

**Figure 5. Email details and authentication**  
The email details show the sender and recipient. The authentication results show that SPF, DKIM, and DMARC passed.

![Email details showing the sender, recipient, and authentication results](images/mini-project-2-ss05.png)
