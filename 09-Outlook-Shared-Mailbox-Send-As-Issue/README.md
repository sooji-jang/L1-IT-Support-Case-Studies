
# Case 09 — Outlook Shared Mailbox: Unable to Send Email

**Environment:** Microsoft 365 Business Premium · Exchange Online · Outlook on the web  
**Lab user:** David Brown  
**Shared mailbox:** TECHCORP Finance (`techcorpfinance@techcorp993.onmicrosoft.com`)  
**Outcome:** Resolved in the lab · ServiceNow documentation pending

## Incident Summary

A Finance employee reports that they can open the department's shared mailbox and read messages, but cannot send an email from the shared address. Outlook displays:

> Couldn't send this message.

In this controlled lab, the sending issue was reproduced by removing the test user's **Send As** permission while retaining **Read and manage (Full Access)**. The lab began with a successful shared-mailbox send to establish a working baseline.

![Outlook shared mailbox send failure](02-Outlook-Send-Failure.png)

## Initial Triage & Basic Checks

| Question or check | Finding |
|---|---|
| Which mailbox is affected? | TECHCORP Finance shared mailbox. |
| Which user is affected? | David Brown (lab account). |
| Can the user open the shared mailbox? | Yes — the Finance mailbox and Inbox opened. |
| Can the user send from the shared address? | No — Outlook displayed “Couldn't send this message” during the fault test. |
| Was sending previously functional? | Yes — a baseline test email was received before the permission change. |
| Is the issue affecting other users? | Not tested; the lab focused on one account. |

In a live ticket, L1 would also confirm **when the problem began**, **the exact sender address selected**, whether a **non-delivery report** was received, and whether **other authorized members** can send. Those additional user responses were not simulated as completed checks.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User can open shared mailbox but cannot send"] --> B["Confirm sender address and capture exact error"]
    B --> C{"Can user open the shared mailbox?"}
    C -->|No| X["Investigate Full Access or mailbox availability"]
    C -->|Yes| D["Check Exchange mailbox delegation"]
    D --> E{"Send As assigned to user?"}
    E -->|Yes| Y["Check other causes, error details and propagation"]
    E -->|No| F["Confirm request and authorization to grant Send As"]
    F --> G{"Change within technician's authority?"}
    G -->|No| Z["Escalate to authorized Exchange/IAM administrator"]
    G -->|Yes| H["Assign Send As and save"]
    H --> I["Allow change to propagate; retest in fresh session"]
    I --> J{"Message sent and received as shared mailbox?"}
    J -->|No| Y
    J -->|Yes| K["Record verification and resolution"]
```

*The hands-on lab followed the mailbox-access-working → Send As missing → permission restored → delivery-verified path. Authorization and escalation decisions are production procedures; no real approval or escalation occurred in this lab.*

## Investigation & Findings

David could open **TECHCORP Finance** through Outlook on the web using his own work account. This established that access to the mailbox itself was functioning.

After **Send As** was removed in the lab, a new sending attempt from the Finance address returned **“Couldn't send this message.”** An earlier attempt still succeeded shortly after the removal, so a fresh sign-in was used before the failure was reproduced. This timing was consistent with delayed application of the permission change; no separate service fault was established.

In **Microsoft 365 admin center → Teams & groups → Shared mailboxes → TECHCORP Finance → Manage mailbox permissions**, the permissions summary showed:

| Permission | Observed state | Interpretation |
|---|---|---|
| Read and manage (Full Access) | 1 assigned user; David's membership checked separately | David could open and manage mailbox contents. |
| Send As | **0 assigned users** | David was not permitted to send as TECHCORP Finance. |
| Send on behalf | 0 assigned users | No separate Send on Behalf permission was configured. |

![Shared mailbox delegation showing Send As count of zero](03-Missing-Send-As-Permission.png)

**Finding:** The missing **Send As** permission matched the observed inability to send from the shared mailbox. **Full Access does not automatically grant Send As**. The screenshot shows permission counts; David's Full Access membership was verified separately, rather than inferred from the count alone.

## Resolution & Verification

### 1. Restore the required permission

In the controlled lab, **David Brown** was added back under **Send As** for **TECHCORP Finance**. His existing **Read and manage (Full Access)** assignment was left unchanged.

![David Brown assigned Send As permission](04-Send-As-Permission-Restored.png)

This screenshot documents the corrected delegation settings; **it does not by itself establish that email sending had recovered**.

**Production scope:** Granting Send As allows a person to represent the shared mailbox as the sender. L1 should confirm business authorization before requesting or making this change. If delegated permissions do not allow the technician to modify mailbox access, escalate to the authorized Exchange or identity team. No real-world approval was obtained or implied in this lab.

### 2. Retest after the change takes effect

An immediate send attempt still failed after the permission was restored. Instead of repeatedly removing and re-adding the permission, the saved assignment was left in place and the send was tested again after a delay.

Once the permission took effect, David successfully sent a test message **from TECHCORP Finance to his own work Inbox**. The message was received, confirming successful delivery from the shared mailbox address.

![Received test message verifying shared mailbox Send As](05-Shared-Mailbox-Send-Verified.png)

**Verification:** The same task that failed—sending from the Finance shared mailbox—worked after Send As was restored. The observed delay is consistent with Exchange Online permission propagation, but the precise propagation time was not measured.

## Resolution

**Resolved in the lab.** David retained Full Access to the TECHCORP Finance shared mailbox, and restoring **Send As** corrected the sending problem. A new test email sent from the shared mailbox was successfully received.

The key L1 lesson is to distinguish **opening a mailbox** from **sending as that mailbox**, check the relevant delegation rather than resetting unrelated settings, and verify the user's original task after an authorized change.

## ServiceNow Documentation

**Pending — ServiceNow Personal Developer Instance offline.** No incident number, assignment history, user-visible update, or resolution record has been created yet.

When the instance is available, the case will be entered as a **retrospective lab incident** using the actual error, permission findings, correction, and delivery verification. The ticket will clearly distinguish simulated user intake and authorization from actions performed during the lab.

<!-- Planned screenshots, not yet created:
01-ServiceNow-Incident.png
06-ServiceNow-Resolution.png
-->
