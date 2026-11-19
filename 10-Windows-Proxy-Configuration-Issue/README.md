
# Case 10 — Windows 11: Websites Fail Due to Incorrect Proxy Settings

**Environment:** Windows 11 (CLIENT1, VirtualBox) · Microsoft Edge · Windows Proxy · PowerShell  
**Lab user:** Abel Tuter (`TECHCORP\abel.tuter`)  
**Affected device:** CLIENT1  
**Outcome:** Resolved and verified in the lab · ServiceNow documentation deferred

## Incident Summary

An employee reports that websites needed for work are not loading on their Windows 11 computer. Microsoft Edge displays:

> Hmmm… can't reach this page  
> www.microsoft.com took too long to respond

In this controlled lab, the issue was reproduced by configuring an unreachable manual proxy (`192.0.2.10:8080`). This simulates a plausible workplace issue in which an outdated or incorrect proxy configuration remains on a workstation.

The investigation focused on reproducing the reported symptom, identifying the cause, correcting the configuration, and verifying that website access was restored.

![Microsoft Edge website connection failure](02-Edge-Website-Connection-Failure.png)

## Initial Triage & Basic Checks

| Question or check | Finding |
|---|---|
| What problem is the user experiencing? | Websites fail to load in Microsoft Edge. |
| Which user and device are affected? | Abel Tuter on CLIENT1. |
| What error appears? | "Hmmm… can't reach this page" and "www.microsoft.com took too long to respond." |
| Does the issue affect multiple websites? | Yes. Microsoft.com and Wikipedia.org both failed. |
| Are other employees affected? | Not tested; the lab reproduced the issue on one workstation. |
| When did the issue begin? | Not established in the lab. |

In a real incident, L1 would also ask when the problem started, which work-related websites are affected, whether the user is connected to a VPN, and whether colleagues can access the same websites.

These are recommended first-contact questions, not completed employee interview responses.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports websites failing to load"] --> B["Confirm error and affected websites"]
    B --> C{"Do multiple websites fail?"}
    C -->|No| X["Investigate site-specific or browser issue"]
    C -->|Yes| D["Check relevant network and browser settings"]
    D --> E{"Manual proxy configured?"}
    E -->|No| Y["Continue connectivity and DNS checks"]
    E -->|Yes| F["Test configured proxy address and port"]
    F --> G{"Proxy reachable and approved?"}
    G -->|Yes| Z["Investigate proxy or web-service issue"]
    G -->|No| H["Confirm required configuration and authorization"]
    H --> I{"Change within L1 authority?"}
    I -->|No| J["Escalate to authorized IT team"]
    I -->|Yes| K["Correct obsolete proxy configuration"]
    K --> L["Retest previously failing websites"]
    L --> M{"Websites load successfully?"}
    M -->|No| Y
    M -->|Yes| N["Document verification and resolution"]
```

*The completed lab followed the multiple-sites-failing → manual-proxy-found → proxy-unreachable → proxy-disabled → website-access-restored path. Other branches describe possible production troubleshooting decisions, not additional checks performed.*

## Investigation & Findings

### 1. Confirm the scope of the browsing failure

While signed in as Abel on CLIENT1, Microsoft Edge failed to open `https://www.microsoft.com`.

The browser displayed:

> Hmmm… can't reach this page  
> www.microsoft.com took too long to respond

A second website, `https://www.wikipedia.org`, also failed to load.

**Finding:** The issue affected multiple websites rather than a single destination.

### 2. Inspect Windows proxy configuration

Navigated to:

**Settings → Network & internet → Proxy → Manual proxy setup → Edit**

The following configuration was found:

| Setting | Observed value |
|---|---|
| Use a proxy server | On |
| Proxy IP address | `192.0.2.10` |
| Port | `8080` |

![Windows manual proxy configuration](03-Windows-Proxy-Configuration.png)

**Finding:** A manual proxy was enabled and configured to redirect web requests through `192.0.2.10:8080`.

The address `192.0.2.10` is a documentation-only test address used to simulate an unreachable proxy. It does not represent an actual corporate proxy server.

### 3. Test connectivity to the configured proxy

Opened PowerShell on CLIENT1 and ran:

```powershell
Test-NetConnection 192.0.2.10 -Port 8080
```

**Observed result:**

```text
TcpTestSucceeded : False
```

![Failed TCP connectivity test to configured proxy](04-Proxy-Connectivity-Test.png)

**Finding:** CLIENT1 could not establish a TCP connection to the configured proxy server on port `8080`.

This supported the suspected proxy-related issue. The failed TCP test alone did not prove the root cause; browser access was tested again after the configuration was corrected.

## Resolution & Verification

### 1. Restore the working proxy configuration

Navigated to:

**Settings → Network & internet → Proxy → Manual proxy setup → Edit**

Changed:

**Use a proxy server: On → Off**

Saved the configuration.

The controlled lab's original working configuration did not require a manual proxy.

**Production authorization:** In a workplace, L1 should confirm whether a proxy is required by organizational policy before disabling it. If the configuration is enforced through Group Policy, Intune, or security controls, or the technician lacks authorization, the issue should be escalated to the appropriate network, endpoint, or security team.

No actual corporate approval or escalation occurred in this lab.

### 2. Verify website access

After disabling the incorrect proxy, opened a fresh Microsoft Edge InPrivate window.

Retested both previously failing websites:

| Website | Verification result |
|---|---|
| `https://www.microsoft.com` | Opened successfully |
| `https://www.wikipedia.org` | Opened successfully |

![Microsoft website access restored](05-Website-Access-Restored.png)

**Verification:** Both websites that failed before the correction loaded successfully afterward.

Screenshot 05 documents Microsoft.com loading. Wikipedia's successful result was observed separately.

This verifies the technical resolution in the lab; it does not represent independent confirmation from a real employee.

## Resolution

**Resolved and verified in the lab.**

An unreachable manual proxy (`192.0.2.10:8080`) was interfering with web browsing on CLIENT1.

The configured proxy failed TCP connectivity testing. After the manual proxy was disabled, both previously inaccessible websites loaded successfully.

**L1 takeaway:** Start with the user's reported problem, determine its scope, investigate relevant configurations, validate suspected causes, make authorized changes, and verify the original task before closing the incident.

## ServiceNow Documentation

**Deferred — ServiceNow is available, but incident creation is postponed while incident numbering is organized.**

No ServiceNow incident number, assignment history, work notes, customer-visible comments, or resolution record is claimed for this case yet.

The incident will be documented retrospectively using the actual lab findings, actions, and verification results. Simulated employee communication and authorization will be clearly distinguished from performed technical work.

<!-- Planned ServiceNow screenshots:
01-ServiceNow-Incident.png
06-ServiceNow-Resolution.png
-->
