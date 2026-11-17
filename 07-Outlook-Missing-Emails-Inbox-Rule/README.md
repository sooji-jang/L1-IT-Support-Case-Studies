
# Case 07 — Finance Emails Missing from Outlook Inbox

**Category:** Microsoft 365 / Outlook Troubleshooting  
**Ticket Type:** Incident (Simulated)  
**Environment:** Windows 11 | Outlook (new) | Exchange Online | Microsoft 365 Business Premium  
**Affected User:** David Brown — Finance Department  
**Workstation:** CLIENT1 (`TECHCORP\david.brown`)  
**Microsoft 365 Account:** `david.brown@techcorp993.onmicrosoft.com`  
**Status:** Technical resolution verified | ServiceNow documentation pending

---

## 1. Incident Summary

**Simulated user report:**

> "I'm expecting an email from the Finance Department, but it's not showing up in my Inbox. I can receive other emails normally."

David Brown, a Finance employee, reports that an expected departmental email is missing from his Outlook Inbox.

The affected message is:

- **Sender:** TECHCORP Finance (`techcorpfinance@techcorp993.onmicrosoft.com`)
- **Subject:** `November Finance Update - Test`
- **Application:** Outlook (new)

**Business impact:** The user cannot locate an expected work-related email in the usual folder. The exact urgency and operational impact would need to be confirmed during initial triage.

**Controlled lab reproduction:** A sender-based Inbox rule was configured to move incoming messages from TECHCORP Finance to Archive. A new test email was then delivered to Archive instead of remaining in David's Inbox.

The preparation of this fault is separate from the incident investigation documented below.

---

## 2. Initial Triage & Basic Checks

Before investigating, an L1 technician should establish the symptoms, scope, and business impact.

| Initial Triage Question | Purpose |
|---|---|
| Which email are you expecting, and who sent it? | Identify the sender and message to investigate. |
| When was it sent, and when did you last receive emails from this sender? | Establish the timeline and whether the problem is new. |
| Are you receiving emails from other senders? | Determine whether the issue affects all incoming mail or only certain messages. |
| Have you searched your mailbox or checked other folders? | Determine whether the message was moved rather than never delivered. |
| Are other employees experiencing the same issue? | Assess whether the problem is isolated or potentially widespread. |
| How urgently do you need the email? | Establish business impact and ticket priority. |

**Identity verification:** Follow organizational procedures before accessing or modifying a user's mailbox settings.

These questions represent a realistic simulated support intake, not a recorded conversation with an actual employee.

### Confirmed lab findings

- David's Outlook Inbox was accessible.
- Other Finance email had previously arrived normally.
- The expected `November Finance Update - Test` message was not visible in the Inbox.
- The missing email was subsequently found in Archive.

These findings directed the investigation toward mailbox organization and Inbox rules rather than immediately assuming a mail-delivery failure.

---

## 3. Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports Finance email<br/>missing from Outlook Inbox"]

    B["Initial triage:<br/>Which sender and message?<br/>When was it sent?<br/>Are other emails or users affected?<br/>What is the business impact?<br/>Verify identity as required"]

    C["Check Inbox with All filter"]
    D{"Expected email<br/>visible in Inbox?"}

    E["Yes → Investigate filters<br/>or another reported symptom"]

    F["No → Search all folders<br/>for the exact message"]

    G{"Message found?"}

    H["No → Check Junk and Deleted Items;<br/>investigate delivery or escalate"]

    I{"Message located<br/>in Archive?"}

    J["No → Investigate the folder<br/>where the message was found"]

    K["Yes → Check Outlook settings:<br/>Mail → Rules"]

    L{"Enabled rule moves<br/>Finance emails to Archive?"}

    M["No → Investigate other<br/>message-movement causes"]

    N["Yes → Cause identified:<br/>Sender-based Inbox rule"]

    O["Confirm expected behavior<br/>and authorization to change rule"]

    P{"Change authorized?"}

    Q["No → Refer for approval<br/>or escalate with findings"]

    R["Yes → Disable the rule"]

    S["Send a new Finance test email"]

    T{"New email arrives<br/>in Inbox?"}

    U["No → Continue investigation<br/>or escalate with evidence"]

    V["Yes → Verify normal delivery<br/>Offer to restore archived message<br/>Document resolution"]

    A --> B --> C --> D
    D -->|Yes| E
    D -->|No| F --> G
    G -->|No| H
    G -->|Yes| I
    I -->|No| J
    I -->|Yes| K --> L
    L -->|No| M
    L -->|Yes| N --> O --> P
    P -->|No| Q
    P -->|Yes| R --> S --> T
    T -->|No| U
    T -->|Yes| V
```

**Flowchart note:** Alternative branches demonstrate relevant L1 diagnostic decisions. They do not imply that every branch was tested. In the controlled lab, the sender-based rule was disabled without a real organizational approval workflow. In production, an L1 technician would confirm the user's intended mail handling and follow authorization requirements before changing the rule.

---

## 4. Investigation & Findings

### Screenshot 02 — Missing Finance Email

![David's Outlook Inbox showing the expected Finance email is missing](02-Missing-Finance-Email.png)

**What was checked:** David's Outlook Inbox using the All filter.

**Finding:** The previously received Finance email was visible, but `November Finance Update - Test` was absent.

**What this proves:** The expected message was not visible in the user's Inbox.

**What this does not prove:** Whether the message was delivered or why it was missing.

**Next action:** Search the mailbox before investigating mail delivery or changing account settings.

### Screenshot 03 — Finance Email Located in Archive

![Missing Finance email located in Outlook Archive](03-Finance-Email-In-Archive.png)

**What was checked:** Outlook mailbox search and the Archive folder.

**Finding:** `November Finance Update - Test` was located in Archive, showing TECHCORP Finance as the sender.

**What this means:** The message was delivered to David's mailbox but was no longer in the expected folder.

**Why L1 cares:** Finding the message narrows the investigation from a possible delivery failure to unexpected message movement.

**Next action:** Investigate whether an Outlook rule automatically moved the message.

### Screenshot 04 — Inbox Rule Configuration

![Enabled Outlook rule moving TECHCORP Finance emails to Archive](04-Inbox-Rule-Configuration.png)

**What was checked:** Outlook (new) → Settings → Mail → Rules.

**Finding:** An enabled Inbox rule was configured to:

- **Condition:** Message received from TECHCORP Finance.
- **Action:** Move the message to Archive.

**What this means:** Incoming messages matching the sender were configured to be moved automatically from the Inbox.

**Root cause:** An incorrectly configured sender-based Inbox rule redirected Finance emails to Archive.

**Next action:** Disable the rule and verify whether new Finance emails arrive normally.

---

## 5. Resolution & Verification

### Corrective Action

The Finance sender-based Inbox rule was disabled in David's Outlook settings.

**Why disable rather than delete?**

Disabling the rule is reversible and allows the technician to verify the correction without permanently removing the original configuration.

### Screenshot 05 — Finance Email Delivery Restored

![New Finance email delivered to David's Inbox after disabling the rule](05-Finance-Email-Delivery-Restored.png)

**Verification performed:**

1. Disabled the Finance Inbox rule.
2. Sent another test email using the authorized TECHCORP Finance shared mailbox.
3. Opened David's Outlook Inbox.
4. Confirmed the new message arrived in the Inbox.

**Verification subject:** `November Finance Update - Verification`

| Verification | Result |
|---|---|
| Before correction | `November Finance Update - Test` moved automatically to Archive. |
| Inbox rule | Disabled. |
| After correction | `November Finance Update - Verification` arrived in Inbox. |
| New Finance email delivery | Successful. |

**Outcome:** Normal Inbox delivery was restored for newly received Finance messages.

The previously archived email would need to be moved back to the Inbox separately if requested. Its restoration is not recorded as completed in this case.

---

## 6. L1 Scope, Communication & Escalation

### L1 Responsibilities

- Confirm the expected sender, message, timeline, and business impact.
- Search relevant mailbox folders before assuming email delivery failed.
- Review Inbox rules and their effects on incoming messages.
- Follow identity-verification and authorization procedures.
- Apply an approved correction within assigned permissions.
- Verify that the user can receive the expected messages.
- Communicate the outcome and document the investigation.

### When to Escalate

Escalation may be required if:

- The message cannot be located and delivery investigation requires additional Exchange administrative access.
- Messages continue to move unexpectedly after the identified rule is disabled.
- The technician lacks permission or authorization to modify mailbox settings.
- Evidence indicates a broader Exchange Online service or mailbox problem.

A useful escalation should include the affected account, sender and message details, business impact, checks performed, observed results, and the outstanding issue.

**User communication:** In a production incident, explain that the message was found in Archive, confirm the expected Inbox behavior, and provide a completion update after successful verification.

No actual customer confirmation or escalation was performed in this controlled lab.

---

## 7. ServiceNow Documentation — Pending

The ServiceNow Personal Developer Instance was unavailable during this lab. No incident ticket or ticket notes are represented as completed.

When available, the following will be documented:

- Opening incident, affected user, symptoms, scope, and impact.
- Identity-verification and initial-triage records.
- Chronological technician work notes reflecting actual findings.
- Customer-visible progress and resolution updates.
- Root cause, authorized correction, and verification results.

**Reserved screenshots:**

- `01-ServiceNow-Incident.png` — Opening incident and initial triage.
- `06-ServiceNow-Resolution.png` — Final incident record and resolution details.

---

## 8. Key Takeaways

This case demonstrates that an email missing from the Inbox does not necessarily indicate failed delivery.

By checking the user's mailbox before investigating Exchange Online delivery, L1 can narrow down the cause and avoid unnecessary troubleshooting.

**Skills demonstrated:**

- Microsoft Outlook (new) troubleshooting
- Exchange Online mailbox investigation
- Inbox rule analysis
- Evidence-based diagnostic decisions
- L1 authorization and escalation awareness
- Functional verification and technical documentation

**Guiding principle:**

*Work systematically, investigate purposefully, resolve efficiently, and document accurately.*
