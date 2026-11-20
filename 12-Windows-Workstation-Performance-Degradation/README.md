
# Case 12 — Windows Workstation Performance Degradation

**ServiceNow incident:** `INC0010026` · **Status:** Resolved (simulated lab incident)  
**Environment:** Windows 11 Pro (CLIENT1) · VirtualBox · Windows Task Manager · Windows PowerShell · ServiceNow  
**Lab caller:** Abel Tuter  
**Outcome:** CPU utilization returned from 100% during the controlled workload to approximately 3% after the jobs were stopped

## Incident Summary

An employee reports that their Windows workstation has become unusually slow, with delays opening applications and switching between windows. The reported problem affects normal work activities. The incident was recorded in ServiceNow for L1 investigation.

In the isolated CLIENT1 lab, a temporary, CPU-intensive PowerShell background workload was deliberately started to reproduce high resource utilization. The technician's investigation focused on identifying the resource bottleneck, isolating the responsible process, stopping the known test jobs, and verifying that CPU usage returned to its idle range.

![ServiceNow incident for the reported workstation slowdown](01-ServiceNow-Incident.png)

## Initial Triage & First-Contact Assessment

| Question / check | Lab finding |
|---|---|
| What problem was reported? | General workstation slowness, including delays opening applications and switching windows (simulated user report). |
| Which workstation was affected? | CLIENT1, a Windows 11 Pro VM. |
| What was the business impact? | Normal work tasks were reported as slowed; actual employee impact was not measured. |
| Is one application or the whole workstation affected? | The simulated report described system-wide slowness. |
| What was CPU use before the test? | Below 15% after Windows background activity settled. |
| Were memory or disk the main bottleneck? | At the high-CPU observation, Task Manager showed approximately 55% memory usage and 0% disk activity. |
| Were recent updates, hardware faults, or other users checked? | No; these were not established through a real employee interview or production investigation. |

In production, L1 would confirm the onset, frequency, affected applications, recent changes, impact and scope before taking corrective action. A high CPU reading alone does not prove an end-user performance problem.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports slow workstation"] --> B["Confirm symptoms, scope and impact"]
    B --> C["Check CPU, memory and disk in Task Manager"]
    C --> D{"CPU consistently elevated?"}
    D -->|No| E["Investigate memory, disk, application or intermittent issues"]
    D -->|Yes| F["Sort processes by CPU use"]
    F --> G["Identify high-CPU process and its purpose"]
    G --> H{"Safe and authorized to stop?"}
    H -->|No| I["Document findings and escalate"]
    H -->|Yes| J["Stop the identified workload"]
    J --> K["Recheck CPU and workstation response"]
    K --> L{"Resource usage and user task restored?"}
    L -->|No| M["Continue diagnosis or escalate"]
    L -->|Yes| N["Document verification and resolve"]
```

*The hands-on lab followed the high-CPU → PowerShell workload identified → known test jobs stopped → CPU returned to baseline path. The reported application delays and normal responsiveness after remediation were not independently measured; other branches show production troubleshooting decisions rather than actions completed in this lab.*

## Investigation & Findings

### 1. Establish an idle baseline

On CLIENT1, opened **Task Manager → Processes / Performance** and observed resource use after startup activity settled.

**Observed:** CPU utilization dropped below 15% at idle. The VM had 4 GB of RAM and two virtual processors. This gave a reference point for subsequent measurements, although a precise idle average was not recorded.

### 2. Identify the high-CPU process

In the controlled lab, started two temporary PowerShell background jobs that performed repeated calculations. During the workload, opened **Task Manager → Processes** and sorted by CPU utilization.

**Observed:** Total CPU utilization reached **100%**. **Windows PowerShell (3)** appeared as the leading CPU-consuming process; memory utilization was approximately **55%** and disk activity approximately **0%** in the captured view.

![Task Manager showing 100 percent CPU and Windows PowerShell as the main CPU consumer](02-High-CPU-Utilization.png)

**Finding:** CPU saturation coincided with the known synthetic PowerShell workload. This supports CPU contention as the reproduced technical fault. Task Manager alone would not establish why an unfamiliar PowerShell process was running in a production environment.

## Resolution & Verification

### 1. Stop the identified lab workload

Returned to the PowerShell session used to create the test jobs and inspected/stopped the background jobs:

```powershell
Get-Job
Get-Job | Stop-Job
```

**Action:** Stopped the known CPU-generating test jobs. In a production environment, L1 should first establish the process owner and business purpose, and obtain the required authorization rather than terminating an unexplained script or service.

### 2. Verify CPU utilization returned to normal

Reopened **Task Manager → Processes** after the jobs were stopped. CPU utilization decreased, with a temporary period of Windows background activity, then settled to approximately **3%**, consistent with the earlier idle baseline below 15%.

![Task Manager showing CPU utilization restored to the normal idle range](03-CPU-Utilization-Restored.png)

**Verification:** The measured CPU bottleneck cleared after the test jobs were stopped. A separate, measured application-response test and confirmation from a real employee were **not performed**; the verified outcome is restoration of normal CPU utilization in the lab.

## L1 Authorization & Escalation

In a real workplace, L1 may inspect Task Manager, correlate CPU usage with the reported issue, and check whether a process is approved or needed for business operations. Stopping a user-owned, noncritical task may be appropriate when the user and organizational policy permit it. Unknown PowerShell scripts, managed security agents, deployment tools, and system services should not be terminated without authorization; suspicious activity or recurring unexplained CPU use should be escalated.

In this lab, the workload was deliberately created and controlled by the lab administrator, so stopping those specific jobs did not require production approval. **No live employee, organizational authorization, or L2 escalation was involved.**

## ServiceNow Documentation

ServiceNow incident `INC0010026` records the simulated user complaint, technician findings, action taken, customer-visible updates, and resolution notes. The internal work notes distinguish the controlled lab workload from a naturally occurring production fault.

![ServiceNow technician work notes and customer-visible updates](04-ServiceNow-Work-Notes.png)

![ServiceNow incident resolution details](05-ServiceNow-Resolution.png)

The customer-visible messages are simulated ticket communication. They do not establish that Abel Tuter confirmed application responsiveness after the fix.

## Resolution

**CPU utilization restored in the lab.** During a deliberately created PowerShell workload, CLIENT1 reached **100% CPU usage**. Task Manager identified PowerShell as the leading CPU consumer. After stopping the known background jobs, CPU usage returned to approximately **3%**, within the earlier idle range. The scenario demonstrates L1 process identification, targeted remediation, and objective resource verification without claiming an unperformed end-user confirmation.
