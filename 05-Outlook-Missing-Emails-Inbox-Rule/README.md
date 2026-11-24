
# Case 05 — Finance Emails Missing from Outlook Inbox

**Category:** Microsoft 365 / Outlook Troubleshooting  
**Ticket Type:** Incident (Simulated)  
**Environment:** Windows 11 | Outlook (new) | Exchange Online | Microsoft 365 Business Premium  
**Affected User:** David Brown — Finance Department  
**Workstation:** CLIENT1 (`TECHCORP\david.brown`)  
**Microsoft 365 Account:** `david.brown@techcorp993.onmicrosoft.com`  
**ServiceNow Incident:** `INC0010020`  
**Status:** Resolved — Technical verification and ServiceNow documentation completed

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

The investigation, corrective action, and functional verification were subsequently documented in ServiceNow incident `INC0010020`.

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

These questions represent a realistic simulated support intake, not a recorded conversation with an actual employee. No separate identity-verification interaction was recorded during this lab.

### Confirmed Lab Findings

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

**Flowchart note:** Alternative branches demonstrate relevant L1 diagnostic decisions. They do not imply that every branch was tested.

In the controlled lab, the sender-based rule was disabled without a real organizational approval workflow. In production, an L1 technician would confirm the user's intended mail handling and follow authorization requirements before changing the rule.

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

This action was performed in the controlled lab. In production, confirmation of the user's intended mail handling and appropriate authorization would be required before modifying the rule.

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

## 7. ServiceNow Documentation

**Incident:** `INC0010020`  
**Caller:** David Brown  
**Department:** Finance  
**Category:** Software  
**Subcategory:** Application Error  
**Application:** Outlook (new) / Exchange Online  
**Affected account:** `david.brown@techcorp993.onmicrosoft.com`  
**Assigned technician:** ITIL User  
**Final state:** Resolved  
**Platform:** ServiceNow Personal Developer Instance

The completed technical investigation was documented retrospectively in ServiceNow to demonstrate realistic incident management, technician documentation, customer-visible communication, and resolution verification.

### 7.1 Incident Creation & Assignment

Created an incident for the expected Finance email missing from David Brown's Outlook Inbox.

**Short description:**

`Expected Finance email missing from Outlook Inbox`

**Initial incident description:**

> User reports that an expected email from TECHCORP Finance (techcorpfinance@techcorp993.onmicrosoft.com) is not appearing in the Outlook Inbox.
>
> Expected subject: November Finance Update - Test
>
> Affected account: david.brown@techcorp993.onmicrosoft.com  
> Application: Outlook (new)  
> Workstation: CLIENT1
>
> User reports receiving other emails normally. The missing Finance message needs to be located and its delivery or folder placement investigated.
>
> Business impact: Unable to locate the expected work-related Finance email. Exact urgency and operational impact not confirmed.

The incident was assigned to ITIL User and moved to **In Progress** for investigation.

The initial incident description focused on the user-reported symptoms rather than introducing the root cause before troubleshooting.

![ServiceNow Incident In Progress](01-ServiceNow-Incident.png)

### 7.2 Technician Work Notes & Customer Communication

The investigation, corrective action, and verification were documented in the incident's internal Work notes.

**Internal Work notes — INC0010020**

1. Reviewed the reported issue for David Brown (`david.brown@techcorp993.onmicrosoft.com`). The expected `November Finance Update - Test` email from TECHCORP Finance was missing from the Outlook Inbox. Other emails were being received normally.

2. Checked Outlook (new) with the Inbox All filter. Confirmed the expected Finance message was not visible.

3. Searched the mailbox and located the missing message in Archive. This confirmed the message had reached the mailbox but was not in the expected folder.

4. Reviewed **Outlook Settings → Mail → Rules**. Identified an enabled sender-based Inbox rule moving messages from TECHCORP Finance to Archive.

5. Disabled the rule in the controlled lab. In production, the user's intended mail handling and authorization would need to be confirmed before modifying mailbox rules.

6. Sent a new test email from the TECHCORP Finance shared mailbox with subject `November Finance Update - Verification`. Confirmed the new message arrived in David's Inbox.

7. Verified normal Inbox delivery for new Finance messages. The previously archived message was not moved back to the Inbox. No real employee confirmation was obtained.

These notes document the investigation in chronological order and distinguish observed results from the simulated support interaction.

**Customer-visible update — Additional comments**

> We located the missing Finance email in your Outlook Archive folder and identified an Inbox rule that was automatically moving messages from TECHCORP Finance.
>
> The rule has been disabled, and we verified that a new Finance test email arrived successfully in your Inbox.
>
> The original email remains in Archive and can be moved back to your Inbox if needed. Please let us know if you experience any further issues.

The customer-visible message explained what happened, what was corrected, and how successful delivery was verified.

It also accurately communicated that the original email remained in Archive.

This was simulated customer communication recorded in ServiceNow. It does not represent an actual conversation or independent confirmation from a real employee.

![ServiceNow Work Notes and Customer Comments](06-ServiceNow-WorkNotes-And-Comments.png)

### 7.3 Incident Resolution

After the troubleshooting findings, corrective action, and verification were documented, the incident was moved to **Resolved**.

**Resolution code:** Solution provided / Solved (Permanently)

**Resolution summary**

**Root cause:** An enabled sender-based Outlook Inbox rule automatically moved incoming messages from TECHCORP Finance to Archive, preventing them from appearing in David Brown's Inbox.

**Resolution:** Located the missing message in Archive and disabled the Finance sender-based Inbox rule in the controlled lab. No actual organizational approval was obtained.

**Verification:** Sent a new Finance test message with subject `November Finance Update - Verification` and confirmed it arrived successfully in David's Inbox.

**Remaining item:** The original `November Finance Update - Test` message remained in Archive. It was not moved back to the Inbox.

The incident was resolved based on direct functional verification using David's lab mailbox. No separate confirmation from a real employee was obtained.

**L1 authorization boundary:** In production, modifying a user's mailbox rules would require appropriate access, verification of the intended behavior, and compliance with organizational authorization procedures.

![ServiceNow Incident Resolution](07-ServiceNow-Resolution.png)

---

## 8. Key Takeaways

This case demonstrates that an email missing from the Inbox does not necessarily indicate failed delivery.

By locating the message in Archive before investigating Exchange Online mail flow, L1 can narrow the problem efficiently and avoid unnecessary troubleshooting.

Disabling the sender-based rule restored normal Inbox delivery for new messages. The resolution was verified by sending another Finance email and confirming it arrived in the expected folder.

The ServiceNow incident also demonstrates chronological technical documentation, customer-visible communication, and accurate resolution records.

**Skills demonstrated:**

- Microsoft Outlook (new) troubleshooting
- Exchange Online mailbox investigation
- Inbox rule analysis
- Evidence-based diagnostic decisions
- L1 authorization and escalation awareness
- Functional verification
- ServiceNow incident management
- Technician Work notes and customer communication
- Accurate resolution documentation

**Guiding principle:**

*Work systematically, investigate purposefully, resolve efficiently, and document accurately.*
