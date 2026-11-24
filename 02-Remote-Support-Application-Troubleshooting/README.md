
# Case 02 — Remote Support: Application Troubleshooting

## Incident Summary

A user, **Abel Tuter**, reported that diagrams.net would not load in Microsoft Edge. The application displayed the error **"Please ensure JavaScript is enabled,"** preventing the user from opening and editing a workflow diagram needed for work.

The issue was reproduced and resolved through a Microsoft Quick Assist remote-support session in a controlled Windows 11 lab environment.

**ServiceNow Incident:** INC0010029

> **Lab context:** This case simulates an L1 Service Desk incident. The remote-support session, troubleshooting, verification, and ServiceNow documentation were performed in a controlled lab using a ServiceNow Personal Developer Instance.

## Environment

| Component | Details |
|---|---|
| Employee workstation | CLIENT1 — Windows 11 (VirtualBox VM) |
| Support workstation | Physical Windows 11 PC |
| Remote support tool | Microsoft Quick Assist |
| Affected application | diagrams.net (Microsoft Edge) |
| Service management | ServiceNow Personal Developer Instance |
| Domain | `techcorp.local` |

## Initial Triage

The reported error indicated a possible browser configuration issue, but the cause needed to be verified before making changes.

The initial troubleshooting focused on:

- Identifying the affected application and exact error message.
- Establishing whether the issue was limited to a particular website.
- Reproducing the failure before changing browser settings.
- Obtaining permission before accessing and controlling the user's workstation remotely.

Microsoft Edge was confirmed to load a general website during baseline testing, helping establish that the browser and network connection were functional before the simulated fault was introduced.

## Investigation and Resolution

### 1. Establish Remote Support and Reproduce the Issue

Established a Microsoft Quick Assist session between the support workstation and CLIENT1.

Screen sharing and remote control were explicitly permitted on CLIENT1 before troubleshooting began.

Reproduced the issue in Microsoft Edge. Navigating to diagrams.net displayed **"Please ensure JavaScript is enabled"** instead of loading the application.

![Application error observed through Quick Assist](02-Application-Error.png)

### 2. Investigate JavaScript Permissions

The error indicated that JavaScript availability was a relevant troubleshooting path.

Opened Microsoft Edge's JavaScript settings and found `https://app.diagrams.net` listed under **Not allowed to use JavaScript**.

This site-specific restriction matched the observed application failure.

![Site-specific JavaScript restriction identified](03-JavaScript-Restriction-Identified.png)

### 3. Correct the Browser Configuration

Removed the JavaScript restriction for `https://app.diagrams.net` without modifying unrelated browser settings.

Refreshed the application and confirmed that diagrams.net loaded successfully.

Created a blank diagram to verify that the editor was functional, rather than relying solely on the disappearance of the error message.

![Application functionality restored through Quick Assist](04-Application-Functionality-Restored.png)

### 4. Complete Remote Support and Documentation

Ended the Quick Assist session after verifying the application.

Documented the investigation, identified cause, corrective action, and verification results in ServiceNow incident **INC0010029**.

Recorded three chronological internal work notes and a customer-visible update explaining that the browser issue had been corrected.

![ServiceNow work notes and customer communication](05-ServiceNow-Work-Notes-and-Comments.png)

## Resolution

**Status: Resolved**

**Root cause:** A site-specific JavaScript restriction in Microsoft Edge prevented diagrams.net from loading.

**Corrective action:** Removed the restriction for the affected website.

**Verification:** diagrams.net loaded successfully, and a blank diagram was created in the editor.

No application reinstallation or broader browser configuration changes were required.

The resolution and verification were recorded in ServiceNow.

![Resolved ServiceNow incident](06-ServiceNow-Resolution.png)

## L1 Support Scope and Escalation

The issue was resolved within the simulated L1 support scope through an approved remote session, focused browser troubleshooting, and a site-specific configuration correction.

In a production environment, the technician would first confirm that the browser setting was not intentionally enforced by organizational policy. Policy-managed restrictions or changes requiring additional authorization would be escalated rather than overridden.

## Outcome

Restored access to diagrams.net through Quick Assist and verified that the affected application was functional.

This case demonstrates:

- Attended remote support with user permission.
- First-contact application troubleshooting.
- Evidence-based root cause identification.
- Targeted browser configuration correction.
- Functional verification before incident resolution.
- Accurate ServiceNow work notes, customer communication, and resolution documentation.

The incident was documented and resolved in the simulated ServiceNow environment.
