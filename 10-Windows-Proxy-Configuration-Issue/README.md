
# Case 10 — Windows 11: Websites Fail Due to Incorrect Proxy Settings

**Category:** Windows 11 / Network Connectivity Troubleshooting  
**Ticket Type:** Incident (Simulated)  
**Environment:** Windows 11 (CLIENT1, VirtualBox) | Microsoft Edge | Windows Proxy | PowerShell  
**Affected User:** Abel Tuter (`TECHCORP\abel.tuter`)  
**Workstation:** CLIENT1  
**ServiceNow Incident:** `INC0010024`  
**Status:** Resolved — Technical verification and ServiceNow documentation completed

---

## 1. Incident Summary

**Simulated user report:**

> "I can't open websites I need for work. Microsoft Edge keeps telling me the page can't be reached."

An employee reported that multiple websites were not loading in Microsoft Edge on their Windows 11 workstation.

When attempting to access Microsoft.com, Edge displayed:

> Hmmm… can't reach this page  
> www.microsoft.com took too long to respond

**Business impact:** The user could not access websites needed for work. The exact urgency and operational impact would need to be confirmed during initial triage.

**Controlled lab reproduction:** An unreachable manual proxy (`192.0.2.10:8080`) was configured on CLIENT1 to simulate an incorrect or outdated workstation proxy setting.

This deliberate configuration was part of lab fault preparation, separate from the incident investigation.

The investigation focused on confirming the reported browsing failure, identifying the cause, correcting the configuration, and verifying that the affected websites loaded successfully.

The technical investigation and resolution were subsequently documented in ServiceNow incident `INC0010024`.

---

## 2. Initial Triage & Basic Checks

The initial assessment focused on identifying the scope of the browsing problem and determining whether it affected individual websites or general web access.

| Question or Check | Finding |
|---|---|
| What problem is the user experiencing? | Websites fail to load in Microsoft Edge |
| Which user and device are affected? | Abel Tuter on CLIENT1 |
| What error appears? | "Hmmm… can't reach this page" and "www.microsoft.com took too long to respond" |
| Does the issue affect multiple websites? | Yes — Microsoft.com and Wikipedia.org both failed |
| Are other employees affected? | Not tested; the lab reproduced the issue on one workstation |
| When did the issue begin? | Not established in the lab |
| Business impact | Work-related website access unavailable; exact urgency not established |

### Additional L1 Triage Considerations

During a real support interaction, L1 should also ask:

- When did the problem start?
- Which work-related websites are affected?
- Does the problem occur in another browser?
- Is the workstation connected to a VPN?
- Are colleagues experiencing similar issues?
- Is the employee able to continue working?

These questions illustrate realistic first-contact troubleshooting. They do not represent additional tests or completed conversations with an actual employee.

**Initial finding:** Multiple websites failed to load, suggesting the problem was not limited to one destination.

This justified reviewing relevant network and browser configuration before investigating individual websites.

---

## 3. Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports websites<br/>failing to load"]

    B["Initial triage:<br/>Confirm error, affected websites,<br/>device and business impact"]

    C{"Do multiple<br/>websites fail?"}

    D["No → Investigate site-specific<br/>or browser-related issue"]

    E["Yes → Review relevant<br/>network and browser settings"]

    F{"Manual proxy<br/>configured?"}

    G["No → Continue connectivity<br/>and DNS investigation"]

    H["Yes → Test configured<br/>proxy address and port"]

    I{"Proxy reachable<br/>and approved?"}

    J["Yes → Investigate proxy<br/>or web-service issue"]

    K["No → Confirm required<br/>configuration and authorization"]

    L{"Change within<br/>L1 authority?"}

    M["No → Escalate to authorized<br/>network, endpoint or security team"]

    N["Yes → Correct obsolete<br/>manual proxy configuration"]

    O["Retest the previously<br/>failing websites"]

    P{"Websites load<br/>successfully?"}

    Q["No → Continue network<br/>investigation or escalate"]

    R["Yes → Verify original task<br/>Document findings and resolution"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| E --> F
    F -->|No| G
    F -->|Yes| H --> I
    I -->|Yes| J
    I -->|No| K --> L
    L -->|No| M
    L -->|Yes| N --> O --> P
    P -->|No| Q
    P -->|Yes| R
```

**Troubleshooting note:** Alternative branches illustrate realistic L1 diagnostic decisions and do not imply that every branch was tested.

The completed lab followed the multiple-websites-failing → manual-proxy-found → proxy-unreachable → proxy-disabled → website-access-restored path.

In production, L1 must confirm whether the proxy is required by organizational policy and whether the technician is authorized to modify it.

No real organizational approval or escalation occurred in this controlled lab.

---

## 4. Investigation & Findings

### 4.1 Confirm the Website Connection Failure

On CLIENT1, signed in as `TECHCORP\abel.tuter`, opened Microsoft Edge and attempted to access:

`https://www.microsoft.com`

Edge displayed:

> Hmmm… can't reach this page  
> www.microsoft.com took too long to respond

A second website was also tested:

`https://www.wikipedia.org`

Both websites failed to load.

![Microsoft Edge website connection failure](02-Edge-Website-Connection-Failure.png)

**What was checked:** Whether the browsing failure affected more than one website.

**Finding:** Microsoft.com and Wikipedia.org were inaccessible.

**What this proves:** The problem affected multiple destinations during the lab test.

**What this does not prove:** Whether the cause involved DNS, network connectivity, proxy settings, or another browser-related configuration.

**Next action:** Review relevant Windows network and proxy settings.

### 4.2 Inspect Windows Proxy Configuration

Opened:

**Settings → Network & internet → Proxy → Manual proxy setup → Edit**

The following configuration was present:

| Setting | Observed Value |
|---|---|
| Use a proxy server | On |
| Proxy IP address | `192.0.2.10` |
| Port | `8080` |

![Windows manual proxy configuration](03-Windows-Proxy-Configuration.png)

**Finding:** Windows was configured to use a manual proxy at `192.0.2.10:8080`.

The address `192.0.2.10` belongs to a documentation-only address range and was intentionally used to simulate an unreachable proxy. It was not an actual corporate proxy server.

**What this screenshot proves:** An explicit manual proxy configuration was enabled.

**What it does not prove:** That the configured proxy was unreachable or that it caused the browsing failure.

**Next action:** Test connectivity to the configured proxy address and port.

### 4.3 Test Connectivity to the Configured Proxy

Opened PowerShell on CLIENT1 and ran:

```powershell
Test-NetConnection 192.0.2.10 -Port 8080
```

**Observed result:**

```text
TcpTestSucceeded : False
```

![Failed TCP connectivity test to configured proxy](04-Proxy-Connectivity-Test.png)

**Finding:** CLIENT1 could not establish a TCP connection to the configured proxy address on port `8080`.

**What this means:** The manually configured proxy endpoint was unreachable during the test.

**Why L1 cares:** A failed connection to the configured proxy provides a specific troubleshooting lead when multiple websites are inaccessible.

**What this screenshot does not prove:** A failed TCP test alone does not establish the complete root cause of a browsing problem.

**Next action:** Confirm the expected proxy configuration and, if authorized, correct it before retesting the original issue.

---

## 5. Resolution & Verification

### 5.1 Correct the Manual Proxy Configuration

The controlled lab's original working configuration did not require a manual proxy.

Opened:

**Settings → Network & internet → Proxy → Manual proxy setup → Edit**

Changed:

**Use a proxy server: On → Off**

Saved the configuration.

This removed the incorrect manual proxy setting from the lab workstation.

**Production authorization:** In a workplace, disabling a proxy may affect security monitoring, web filtering, or required network access.

L1 should confirm the organization's expected proxy configuration before making changes.

If proxy settings are enforced through Group Policy, Intune, or another security control, or if the technician lacks authorization, the issue should be escalated to the appropriate team.

No real organizational approval was obtained during this lab.

### 5.2 Verify Website Access

After correcting the configuration, opened a fresh Microsoft Edge InPrivate window.

Retested both websites that had failed before the correction.

| Website | Before Correction | After Correction |
|---|---|---|
| `https://www.microsoft.com` | Failed to load | Opened successfully |
| `https://www.wikipedia.org` | Failed to load | Opened successfully |

![Microsoft website access restored](05-Website-Access-Restored.png)

**What was verified:** The previously inaccessible websites could now be opened successfully.

**What this screenshot proves:** Microsoft.com loaded in Edge after the proxy configuration was corrected.

**Additional observation:** Wikipedia.org also loaded successfully, although that result was verified separately and is not shown in Screenshot 05.

**Outcome:** Website access was restored on CLIENT1.

The before-and-after results supported the conclusion that the incorrect manual proxy configuration caused the browsing failure.

This was direct technical verification in the controlled lab, not independent confirmation from a real employee.

---

## 6. L1 Scope, Communication & Escalation

### L1 Responsibilities

An L1 technician may be responsible for:

- Confirming the affected user, workstation, and websites.
- Capturing the exact browser error.
- Determining whether the issue affects one or multiple websites.
- Reviewing permitted Windows network and proxy settings.
- Using basic connectivity tests to narrow down the cause.
- Confirming expected organizational configurations.
- Applying authorized corrections within assigned permissions.
- Retesting the original reported issue.
- Communicating the outcome and documenting the incident.

### When to Escalate

Escalation may be required when:

- The proxy configuration is required by organizational policy.
- The setting is enforced through Group Policy, Intune, or another management platform.
- The technician lacks authorization to change proxy settings.
- The configured corporate proxy is unavailable.
- Website access remains unsuccessful after an approved correction.
- Multiple employees or devices experience the same connectivity problem.

A useful escalation should include the affected device, user impact, exact browser error, proxy configuration, connectivity-test results, and troubleshooting actions performed.

### Important Authorization Boundary

**Identifying an incorrect proxy configuration does not automatically authorize disabling it.**

In the controlled lab, the manually configured proxy was intentionally introduced and did not represent a required corporate setting.

In production, L1 must follow organizational configuration and security policies before modifying network settings.

No real organizational approval or escalation was performed in this case.

---

## 7. ServiceNow Documentation

**Incident:** `INC0010024`  
**Caller:** Abel Tuter  
**Affected workstation:** CLIENT1  
**Affected application:** Microsoft Edge  
**Issue classification:** Network / Website Connectivity  
**Assigned technician:** ITIL User  
**Final state:** Resolved  
**Platform:** ServiceNow Personal Developer Instance

The completed technical investigation was documented retrospectively in ServiceNow to demonstrate realistic L1 incident management, chronological troubleshooting documentation, customer-visible communication, and resolution verification.

The ServiceNow record distinguishes the simulated user interaction and authorization process from the actual technical work completed in the controlled lab.

### 7.1 Incident Creation & Assignment

Created an incident for Abel Tuter's inability to access multiple websites through Microsoft Edge.

**Short description:**

`Multiple websites fail to load in Edge on CLIENT1`

**Initial incident description:**

> User reports that multiple websites are not loading in Microsoft Edge on CLIENT1.
>
> Affected user: Abel Tuter  
> Account: TECHCORP\abel.tuter  
> Workstation: CLIENT1  
> Application: Microsoft Edge
>
> When attempting to open www.microsoft.com, Edge displays:
>
> "Hmmm… can't reach this page"  
> "www.microsoft.com took too long to respond."
>
> The issue also affects www.wikipedia.org.
>
> Business impact: Unable to access websites needed for work. Exact urgency and operational impact require confirmation.
>
> Initial investigation is required to determine whether the issue involves browser configuration, network connectivity, DNS, or another network-related setting.

The incident was assigned to **ITIL User** and moved to **In Progress**.

The opening incident focused on the user-reported browsing failure rather than presenting the proxy setting as the root cause before investigation.

![ServiceNow Incident In Progress](01-ServiceNow-Incident.png)

### 7.2 Technician Work Notes & Customer Communication

The investigation, corrective action, and verification were documented in chronological internal Work notes.

**Internal Work notes — INC0010024**

1. Reviewed the reported browsing issue for Abel Tuter (`TECHCORP\abel.tuter`) on CLIENT1. Microsoft Edge displayed "Hmmm… can't reach this page" and "www.microsoft.com took too long to respond."

2. Confirmed the issue affected multiple websites. Both microsoft.com and wikipedia.org failed to load in Edge.

3. Checked **Settings → Network & internet → Proxy → Manual proxy setup**. Found "Use a proxy server" enabled with address `192.0.2.10` and port `8080`.

4. Ran `Test-NetConnection 192.0.2.10 -Port 8080` in PowerShell. Result: `TcpTestSucceeded = False`. CLIENT1 could not establish a TCP connection to the configured proxy.

5. Identified the unreachable manual proxy as the suspected cause. Confirmed the controlled lab's original working configuration did not require a manual proxy. In production, organizational proxy requirements and authorization would need to be verified before changing this setting.

6. Disabled "Use a proxy server" and saved the Windows proxy configuration. No real organizational approval or escalation was performed in this lab.

7. Opened a fresh Microsoft Edge InPrivate window and retested both previously failing websites. Confirmed microsoft.com and wikipedia.org loaded successfully.

8. Verified web browsing functionality was restored on CLIENT1. The proxy configuration was confirmed as the cause through the successful before-and-after test. No independent confirmation from a real employee was obtained.

These notes document the investigation in chronological order, including the observed error, configuration findings, network test, corrective action, and verification results.

**Customer-visible update — Additional comments**

> The website access issue on your workstation has been resolved.
>
> We corrected a network configuration setting and verified that both Microsoft.com and Wikipedia.org now load successfully in Microsoft Edge.
>
> Please let us know if you experience any further issues accessing websites.

The customer-visible communication explains the outcome without unnecessary technical details.

The update was recorded as part of the simulated ServiceNow workflow. It does not represent a real conversation or separate confirmation from an employee.

![ServiceNow Work Notes and Customer Comments](06-ServiceNow-WorkNotes-And-Comments.png)

### 7.3 Incident Resolution

After documenting the investigation, corrective action, and verification, the incident was moved to **Resolved**.

**Resolution summary**

**Root cause:** An incorrect manual proxy configuration (`192.0.2.10:8080`) prevented Microsoft Edge from loading websites on CLIENT1. TCP connectivity testing showed that the configured proxy endpoint was unreachable.

**Resolution:** Disabled the manual proxy setting in Windows 11, restoring the controlled lab's original working network configuration. No real organizational authorization or escalation was performed.

**Verification:** Opened a fresh Microsoft Edge InPrivate window and confirmed that both previously failing websites, Microsoft.com and Wikipedia.org, loaded successfully.

The incident was resolved based on direct functional verification on CLIENT1.

No independent confirmation from a real employee was obtained.

**L1 authorization boundary:** In production, proxy configuration changes would require confirmation of organizational policy and appropriate authorization. Enforced or security-sensitive proxy settings should be referred to the responsible IT team.

![ServiceNow Incident Resolution](07-ServiceNow-Resolution.png)

---

## 8. Key Takeaways

This case demonstrates that website connection failures do not always indicate a DNS problem, network outage, or unavailable website.

The investigation identified an enabled manual proxy and confirmed that its configured endpoint was unreachable.

Rather than changing unrelated browser or network settings, the controlled lab correction addressed the identified configuration.

The resolution was verified by reopening both previously inaccessible websites.

The completed ServiceNow incident also demonstrates chronological technician documentation, clear customer communication, appropriate authorization judgment, and accurate resolution records.

**Skills demonstrated:**

- Windows 11 network troubleshooting
- Microsoft Edge connectivity investigation
- Windows manual proxy configuration
- PowerShell `Test-NetConnection`
- Evidence-based diagnostic decisions
- Distinguishing suspected causes from verified causes
- L1 configuration and authorization judgment
- Functional website-access verification
- ServiceNow incident management
- Chronological technician Work notes
- Customer-visible communication
- Accurate resolution documentation

**Guiding principle:**

*Work systematically, investigate purposefully, resolve efficiently, and document accurately.*
