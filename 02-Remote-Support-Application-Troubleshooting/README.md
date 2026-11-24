
# Case 02 — Remote Support: Application Troubleshooting

**ServiceNow incident:** `INC0010029` · **Status:** Resolved  
**Environment:** Windows 11 (CLIENT1) · Microsoft Quick Assist · Microsoft Edge · ServiceNow  
**User:** Abel Tuter  
**Outcome:** diagrams.net functionality restored through remote troubleshooting

## Incident Summary

An employee reported that diagrams.net would not load in Microsoft Edge, displaying the error **"Please ensure JavaScript is enabled."** The issue prevented Abel Tuter from opening and editing a workflow diagram needed for work.

The objective was to investigate the application failure through an authorized remote-support session, identify the cause, restore functionality, and verify that the original task could be completed.

![ServiceNow incident opened for the reported application issue](01-ServiceNow-Incident.png)

## Initial Triage & First-Contact Assessment

| Question / Check | Finding |
|---|---|
| What is the reported problem? | diagrams.net fails to load in Microsoft Edge. |
| What error appears? | "Please ensure JavaScript is enabled." |
| Who and what are affected? | Abel Tuter; diagrams.net on CLIENT1. |
| What is the business impact? | Unable to open or edit a workflow diagram. |
| Is remote assistance authorized? | Screen sharing and remote control were permitted through Quick Assist. |
| When did the issue begin? | Not established through a user interview. |

The investigation focused on reproducing the error and checking browser configuration before considering broader corrective actions.

## Investigation & Findings

### 1. Establish Remote Support and Reproduce the Issue

Connected to CLIENT1 using Microsoft Quick Assist. Screen sharing and remote control were permitted before troubleshooting.

Opened diagrams.net in Microsoft Edge and reproduced the reported error:

**"Please ensure JavaScript is enabled."**

![Application loading error observed through Quick Assist](02-Application-Error.png)

**Finding:** The application could not load, and the error indicated that JavaScript permissions were a relevant area to investigate. The message alone did not establish whether JavaScript was disabled globally or restricted for the affected website.

### 2. Check Microsoft Edge JavaScript Permissions

Opened Microsoft Edge's JavaScript settings:

`edge://settings/content/javascript`

Found `https://app.diagrams.net` listed under **Not allowed to use JavaScript**.

![Site-specific JavaScript restriction identified in Microsoft Edge](03-JavaScript-Restriction-Identified.png)

**Finding:** The site-specific restriction explained why diagrams.net could not load. The issue was associated with the browser's website permissions rather than a confirmed application installation or network failure.

## Resolution & Verification

### 1. Correct the Browser Setting

Removed `https://app.diagrams.net` from the blocked JavaScript list in Microsoft Edge.

The change was limited to the affected website. No browser reset, application reinstallation, or unrelated configuration changes were required.

### 2. Retest the Original Task

Refreshed diagrams.net through the Quick Assist session.

**Verified:**
- The application loaded without the previous error.
- The diagram editor opened successfully.
- A blank diagram could be created.

![diagrams.net editor functioning after the browser correction](04-Application-Functionality-Restored.png)

**Verification:** The original application task worked after the JavaScript restriction was removed. The result was verified directly during the remote session.

The Quick Assist session was ended after troubleshooting.

## L1 Authorization & Escalation

Remote screen sharing and control require the user's permission. In a workplace, L1 would also follow the organization's approved remote-support procedures before accessing an employee's computer.

The correction was limited to a site-specific browser setting. If the restriction had been enforced through organizational policy, L1 would verify the intended configuration and escalate to the appropriate administration team rather than override it.

No escalation was required for the simulated issue.

## ServiceNow Documentation

Documented the incident in ServiceNow as `INC0010029`, including three chronological internal work notes:

1. **Initial investigation:** Established the Quick Assist session and reproduced the application error.
2. **Root cause identified:** Found the site-specific JavaScript restriction in Microsoft Edge.
3. **Resolution and verification:** Removed the restriction, confirmed editor functionality, and ended the remote session.

A customer-visible update explained that the browser setting had been corrected and the application tested successfully.

![ServiceNow work notes and customer-visible update](05-ServiceNow-Work-Notes-and-Comments.png)

The incident was marked **Resolved**, with resolution notes recording the corrective action and successful verification.

![Resolved ServiceNow incident with resolution information](06-ServiceNow-Resolution.png)

## Outcome

**Resolved and verified.** A site-specific JavaScript restriction prevented diagrams.net from loading in Microsoft Edge. After removing the restriction through Quick Assist, the application opened successfully and a new diagram could be created.

The incident was documented and resolved in ServiceNow.
