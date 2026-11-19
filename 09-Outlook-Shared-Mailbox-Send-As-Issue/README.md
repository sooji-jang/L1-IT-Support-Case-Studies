
# Case 09 — Outlook Shared Mailbox: Unable to Send Email

**Category:** Microsoft 365 / Exchange Online  
**Ticket Type:** Incident (Simulated)  
**Environment:** Microsoft 365 Business Premium | Exchange Online | Outlook on the web  
**Affected User:** David Brown — Finance Department  
**Microsoft 365 Account:** `david.brown@techcorp993.onmicrosoft.com`  
**Shared Mailbox:** TECHCORP Finance (`techcorpfinance@techcorp993.onmicrosoft.com`)  
**ServiceNow Incident:** `INC0010023`  
**Status:** Resolved — Technical verification and ServiceNow documentation completed

---

## 1. Incident Summary

**Simulated user report:**

> "I can open the Finance shared mailbox and read emails, but I can't send messages from it. Outlook says, 'Couldn't send this message.'"

David Brown, a Finance employee, reported being unable to send email from the TECHCORP Finance shared mailbox using Outlook on the web.

Although the shared mailbox and its Inbox were accessible, sending from the shared address failed.

**Business impact:** The user could not send work-related email using the Finance shared mailbox. The exact urgency and operational impact would need to be confirmed during initial triage.

**Controlled lab reproduction:** The lab began with a successful shared-mailbox send to establish a working baseline. David's Send As permission was then removed while his existing Read and manage (Full Access) permission was retained.

After the permission change took effect, Outlook displayed:

> Couldn't send this message.

The deliberate permission change was part of lab fault preparation, separate from the incident investigation.

The technical investigation, corrective action, and verification were subsequently documented in ServiceNow incident `INC0010023`.

---

## 2. Initial Triage & Basic Checks

The initial assessment focused on distinguishing a shared-mailbox access issue from a sending-permission problem.

| Question or Check | Finding |
|---|---|
| Which mailbox is affected? | TECHCORP Finance shared mailbox |
| Which user is affected? | David Brown (lab account) |
| Can the user open the shared mailbox? | Yes — the Finance mailbox and Inbox opened |
| Can the user send from the shared address? | No — Outlook displayed "Couldn't send this message" during the fault test |
| Was sending previously functional? | Yes — a baseline test email was received before the permission change |
| Are other users affected? | Not tested; the lab focused on one account |
| Business impact | Shared-mailbox sending unavailable; exact operational urgency not established |

### Additional L1 Triage Considerations

In a production support interaction, L1 should also confirm:

- When the sending problem began.
- Which address was selected in the From field.
- Whether the error occurs with all recipients or only certain recipients.
- Whether a non-delivery report was received.
- Whether other authorized employees can send from the mailbox.
- Whether the user can send normally from their personal mailbox.

These questions illustrate realistic L1 investigation. They do not represent additional checks or actual conversations completed during the lab.

**Initial finding:** David could open and read the Finance mailbox but could not send from its address.

This directed the investigation toward mailbox delegation and sending permissions rather than immediately changing unrelated Outlook settings.

---

## 3. Troubleshooting Flow

```mermaid
flowchart TD
    A["User can open shared mailbox<br/>but cannot send"]

    B["Initial triage:<br/>Confirm affected mailbox, sender address,<br/>exact error and business impact"]

    C{"Can user open<br/>the shared mailbox?"}

    D["No → Investigate Full Access<br/>or mailbox availability"]

    E["Yes → Review Exchange Online<br/>mailbox delegation"]

    F{"Send As assigned<br/>to affected user?"}

    G["Yes → Investigate other causes,<br/>error details and permission propagation"]

    H["No → Confirm required access<br/>and business authorization"]

    I{"Change authorized and<br/>within technician's permissions?"}

    J["No → Escalate to authorized<br/>Exchange or IAM administrator"]

    K["Yes → Restore Send As<br/>without changing Full Access"]

    L["Allow permission to take effect<br/>Retest in a fresh session"]

    M{"Email sent and received<br/>as shared mailbox?"}

    N["No → Continue investigation<br/>or escalate with evidence"]

    O["Yes → Verify original task,<br/>document findings and resolution"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| E --> F
    F -->|Yes| G
    F -->|No| H --> I
    I -->|No| J
    I -->|Yes| K --> L --> M
    M -->|No| N
    M -->|Yes| O
```

**Troubleshooting note:** Alternative branches illustrate realistic L1 decision-making and do not imply that every branch was tested.

The hands-on lab followed the mailbox-access-working → Send As missing → permission restored → successful delivery verification path.

Authorization and escalation are production requirements. No real organizational approval or escalation occurred during the controlled lab.

---

## 4. Investigation & Findings

### 4.1 Confirm the Shared-Mailbox Sending Failure

David accessed TECHCORP Finance through Outlook on the web using his own Microsoft 365 work account.

**Confirmed findings:**

- The shared mailbox opened successfully.
- David could access the Finance Inbox.
- A baseline test email had been sent and received successfully before the fault was introduced.
- After the Send As permission was removed, a new sending attempt eventually produced an error.

An earlier attempt still succeeded shortly after the permission removal. A fresh sign-in was used before the sending failure was reproduced.

This timing was consistent with delayed application of the delegation change. No separate Exchange Online service fault was established.

![Outlook shared mailbox send failure](02-Outlook-Send-Failure.png)

**What this screenshot proves:** Outlook could not send the attempted message from the shared mailbox during the reproduced fault.

**What it does not prove:** Which specific permission or configuration caused the failure.

**Next action:** Review the shared mailbox's Exchange Online delegation settings.

### 4.2 Review Shared-Mailbox Permissions

Opened:

**Microsoft 365 admin center → Teams & groups → Shared mailboxes → TECHCORP Finance → Manage mailbox permissions**

Reviewed the following permissions:

| Permission | Observed State | Interpretation |
|---|---|---|
| Read and manage (Full Access) | 1 assigned user; David's membership verified separately | David could open and manage mailbox contents |
| Send As | 0 assigned users | David was not permitted to send as TECHCORP Finance |
| Send on behalf | 0 assigned users | No separate Send on Behalf permission was configured |

![Shared mailbox delegation showing Send As count of zero](03-Missing-Send-As-Permission.png)

**Finding:** David retained Full Access to the shared mailbox but no longer had Send As permission.

The screenshot displays permission counts. David's Full Access membership was checked separately rather than inferred from the count alone.

### Why This Matters

**Full Access** allows a user to open and manage a shared mailbox.

**Send As** allows a user to send a message that appears to originate from the shared mailbox address.

These are separate permissions.

Having Full Access does not automatically grant Send As.

**Root cause:** The missing Send As permission matched the observed inability to send from TECHCORP Finance.

**Next action:** Restore the required sending permission under the appropriate authorization process.

---

## 5. Resolution & Verification

### 5.1 Restore the Required Permission

In the controlled lab, David Brown was added back under **Send As** for TECHCORP Finance.

The existing Read and manage (Full Access) assignment was retained.

**Corrective action:**

1. Opened the TECHCORP Finance shared mailbox settings.
2. Selected **Manage mailbox permissions**.
3. Opened **Send As**.
4. Added David Brown.
5. Saved the updated assignment.
6. Confirmed the permission was listed.

![David Brown assigned Send As permission](04-Send-As-Permission-Restored.png)

**What this screenshot proves:** David's Send As assignment was restored.

**What it does not prove:** That the updated permission was already effective for outgoing email.

**Production authorization:** Granting Send As allows an employee to represent the department's shared mailbox as the sender. L1 must confirm the business requirement and follow organizational authorization procedures.

If the technician lacks delegated permission to make the change, the request should be escalated to the authorized Exchange or identity administration team.

No real-world approval was obtained during this lab.

### 5.2 Retest After the Permission Change

An immediate sending attempt still failed after the Send As permission was restored.

Rather than repeatedly removing and re-adding the permission, the saved configuration was left unchanged.

The sending test was repeated after allowing time for the change to take effect.

**Verification performed:**

1. Confirmed David's Send As assignment was present.
2. Accessed the Finance shared mailbox through Outlook on the web.
3. Composed a new test message using TECHCORP Finance as the sender.
4. Sent the message to David's own work Inbox.
5. Opened David's Inbox.
6. Confirmed the test message was received from the Finance shared address.

![Received test message verifying shared mailbox Send As](05-Shared-Mailbox-Send-Verified.png)

### Verification Results

| Verification | Result |
|---|---|
| Shared mailbox access | Successful |
| Full Access permission | Retained |
| Send As permission | Restored |
| Immediate sending attempt | Still failed |
| Sending after permission took effect | Successful |
| Test email delivery | Confirmed in David's Inbox |
| Original reported task | Successfully completed |

**Finding:** David successfully sent and received a test message using the TECHCORP Finance shared mailbox address.

The delay was consistent with Exchange Online permission propagation, but the exact propagation time was not measured.

**Outcome:** Shared-mailbox sending functionality was restored in the controlled lab.

---

## 6. L1 Scope, Communication & Escalation

### L1 Responsibilities

An L1 technician may be responsible for:

- Confirming the affected mailbox and user.
- Capturing the exact sending error.
- Checking whether the shared mailbox can be opened.
- Reviewing mailbox delegation where access is permitted.
- Distinguishing Full Access from Send As permissions.
- Confirming business requirements and authorization.
- Performing an approved change within delegated permissions or coordinating escalation.
- Retesting the original sending task.
- Communicating findings and documenting the resolution.

### When to Escalate

Escalation may be required when:

- Business authorization for Send As access is missing.
- The technician lacks permission to manage mailbox delegation.
- The permission is correctly assigned but sending continues to fail after reasonable propagation time.
- The problem affects multiple users or shared mailboxes.
- The error requires deeper Exchange Online investigation.

A useful escalation should include the affected user, shared mailbox, exact error, business impact, permission findings, tests performed, and relevant timestamps.

### Important Authorization Boundary

**L1 investigation and administrative permission changes are not the same responsibility.**

In this lab, Send As permission was restored using administrator access.

In production, a technician must follow the organization's access-control procedures before granting permission to send as a shared mailbox.

No real organizational approval or escalation was performed in the controlled lab.

---

## 7. ServiceNow Documentation

**Incident:** `INC0010023`  
**Caller:** David Brown  
**Category:** Software  
**Subcategory:** Service  
**Affected service:** Exchange Online / Outlook on the web  
**Affected shared mailbox:** `techcorpfinance@techcorp993.onmicrosoft.com`  
**Assigned technician:** ITIL User  
**Final state:** Resolved  
**Platform:** ServiceNow Personal Developer Instance

The completed technical investigation was documented retrospectively in ServiceNow to demonstrate realistic L1 incident management, technician documentation, customer-visible communication, and resolution verification.

### 7.1 Incident Creation & Assignment

Created an incident for David Brown's inability to send from the TECHCORP Finance shared mailbox.

**Short description:**

`Unable to send email from TECHCORP Finance shared mailbox`

**Initial incident description:**

> User reports being unable to send email from the TECHCORP Finance shared mailbox in Outlook on the web.
>
> Affected user: David Brown  
> User account: david.brown@techcorp993.onmicrosoft.com  
> Shared mailbox: techcorpfinance@techcorp993.onmicrosoft.com  
> Application: Outlook on the web
>
> The user can open the shared mailbox and read messages, but sending from the shared address fails with the error:
>
> "Couldn't send this message."
>
> Business impact: Unable to send work-related email using the Finance shared mailbox. Exact urgency and operational impact require confirmation.
>
> Initial investigation is required to determine whether the issue involves mailbox delegation, account permissions, or another sending-related problem.

The incident was assigned to **ITIL User** and moved to **In Progress**.

The opening description focused on the reported symptoms without revealing the missing Send As permission before the investigation.

![ServiceNow Incident In Progress](01-ServiceNow-Incident.png)

### 7.2 Technician Work Notes & Customer Communication

The investigation, corrective action, and verification were documented in the incident's internal Work notes.

**Internal Work notes — INC0010023**

1. Reviewed the reported issue for David Brown (`david.brown@techcorp993.onmicrosoft.com`). User could open the TECHCORP Finance shared mailbox but received "Couldn't send this message" when attempting to send from the shared address.

2. Confirmed the Finance shared mailbox and Inbox were accessible through Outlook on the web. A baseline test had succeeded before the lab permission change.

3. Reproduced the sending failure after removing Send As permission. An earlier attempt still succeeded shortly after removal; a fresh sign-in was used before the failure was confirmed.

4. Reviewed shared mailbox delegation in the Microsoft 365 admin center. Confirmed David retained Read and manage (Full Access), while Send As showed zero assigned users. Send on behalf also showed zero assigned users.

5. Identified missing Send As permission as the cause. In production, granting this permission would require appropriate business authorization or escalation to the Exchange administration team. No real organizational approval was obtained in this lab.

6. Restored Send As permission for David using lab administrator access. Existing Full Access permission remained unchanged.

7. An immediate sending attempt still failed. Left the corrected permission in place and retested after allowing time for the change to take effect.

8. Successfully sent a new test email from TECHCORP Finance to David's work Inbox and confirmed the message was received. Shared-mailbox sending functionality was restored in the controlled lab. No real employee confirmation was obtained.

These notes record the chronological investigation and explain why the technician waited for the permission change to take effect rather than repeatedly modifying the configuration.

**Customer-visible update — Additional comments**

> The issue preventing you from sending emails from the TECHCORP Finance shared mailbox has been resolved.
>
> We corrected the mailbox sending permissions and successfully tested sending a new email from the Finance shared address. The test message was received as expected.
>
> Please let us know if you experience any further issues sending from the shared mailbox.

The customer-visible update communicates the outcome in clear, nontechnical language.

It describes the successful verification without claiming that a real employee separately confirmed the fix.

The communication was recorded as part of the simulated ServiceNow workflow.

![ServiceNow Work Notes and Customer Comments](06-ServiceNow-WorkNotes-And-Comments.png)

### 7.3 Incident Resolution

After documenting the investigation, correction, and verification, the incident was moved to **Resolved**.

**Resolution summary**

**Root cause:** David Brown retained Full Access to the TECHCORP Finance shared mailbox but lacked Send As permission, preventing him from sending email using the shared address.

**Resolution:** Restored Send As permission for David through the Microsoft 365 admin center using lab administrator access. Existing Full Access permission remained unchanged. No real organizational approval was obtained.

**Verification:** An immediate sending attempt still failed after the change. After allowing time for the updated permission to take effect, successfully sent a new email from TECHCORP Finance to David's work Inbox and confirmed the message was received.

The incident was resolved based on direct functional verification in the controlled lab.

No separate confirmation from a real employee was obtained.

**L1 authorization boundary:** In production, changing shared-mailbox delegation requires appropriate business authorization or escalation to an authorized Exchange administration team.

![ServiceNow Incident Resolution](07-ServiceNow-Resolution.png)

---

## 8. Key Takeaways

This case demonstrates why successful shared-mailbox access does not automatically mean that sending permissions are configured correctly.

David could open and read the Finance mailbox because his Full Access permission remained intact. However, without Send As permission, he could not send messages from the shared address.

The investigation identified the specific delegation issue without changing unrelated mailbox settings.

The permission was restored in the controlled lab, and successful sending was verified by receiving a new test email from the shared mailbox address.

The case also demonstrates the importance of allowing administrative changes to take effect before repeatedly modifying settings.

The completed ServiceNow record documents the investigation, administrative authorization boundary, customer communication, and verified resolution.

**Skills demonstrated:**

- Outlook on the web troubleshooting
- Exchange Online shared-mailbox investigation
- Full Access vs. Send As permission analysis
- Microsoft 365 admin center navigation
- Evidence-based diagnostic decisions
- Exchange Online permission propagation awareness
- L1 access-control and escalation judgment
- End-to-end email sending verification
- ServiceNow incident management
- Chronological technician Work notes
- Customer-visible communication
- Accurate resolution documentation

**Guiding principle:**

*Work systematically, investigate purposefully, resolve efficiently, and document accurately.*
