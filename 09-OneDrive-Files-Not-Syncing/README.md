
# Case 09 — OneDrive Files Not Syncing

**ServiceNow incident:** `INC0010030` · **Status:** Resolved  
**Environment:** Windows 11 (CLIENT1) · Microsoft OneDrive · Microsoft 365 · ServiceNow  
**Lab user:** Abel Tuter (`TECHCORP\abel.tuter`)  
**Outcome:** OneDrive synchronization restored; previously missing file verified online

## Incident Summary

An employee reported that a file saved in their OneDrive folder on CLIENT1 was not appearing in OneDrive online. The issue prevented Abel Tuter from accessing the latest file from another device.

The objective was to determine why the file was not synchronizing, restore synchronization without affecting existing files, and verify that the issue remained resolved after restarting the workstation.

![ServiceNow incident opened for the reported OneDrive synchronization issue](01-ServiceNow-Incident.png)

## Initial Triage & First-Contact Assessment

| Question / Check | Lab Finding |
|---|---|
| What is the reported problem? | A locally saved OneDrive file is missing from OneDrive online. |
| Who and what are affected? | Abel Tuter on CLIENT1. |
| What is the business impact? | The latest file is unavailable from another device. |
| Is the correct Microsoft 365 account connected? | OneDrive was configured using Abel's Microsoft 365 test account. |
| Are previously synchronized files available? | Yes. `Sync-Test.txt` remained accessible online. |
| Is the issue affecting all users? | Not established; testing was limited to CLIENT1. |

In production, L1 would confirm the affected files, last successful synchronization, any visible OneDrive errors, and whether the issue extends to other files or devices before deciding on the next checks.

## Investigation & Findings

### 1. Confirm the Synchronization Failure

On CLIENT1, checked the local OneDrive folder and confirmed that `Sync-Failure-Test.txt` existed.

Compared the folder contents with OneDrive online:

- `Sync-Test.txt` — present locally and online.
- `Sync-Failure-Test.txt` — present locally but missing online.

![Previously synchronized file available while the new file is missing from OneDrive online](02-OneDrive-Sync-Failure.png)

**Finding:** The new file had not reached OneDrive online, while an earlier synchronized file remained available. This confirmed the reported synchronization problem but did not yet establish its cause.

### 2. Check OneDrive Process and Startup Configuration

Opened Task Manager on CLIENT1 and checked whether Microsoft OneDrive was running.

**Observed:**
- Microsoft OneDrive was absent from the running processes.
- No OneDrive cloud icon appeared in the taskbar notification area.
- Microsoft OneDrive was set to **Disabled** under Startup apps.

![Microsoft OneDrive disabled under Windows Startup apps](03-OneDrive-Startup-Disabled.png)

**Finding:** OneDrive was not running because its automatic startup had been disabled. With the synchronization application stopped, newly created files were not being uploaded to OneDrive online.

## Resolution & Verification

### 1. Restore OneDrive Startup and Synchronization

In **Task Manager → Startup apps**, changed Microsoft OneDrive from **Disabled** to **Enabled**.

Launched OneDrive manually to resume synchronization without requiring another restart.

OneDrive subsequently reported that files were synced.

No account reset, application reinstallation, or file recreation was required.

### 2. Verify the Previously Missing File

Opened Abel's OneDrive online and checked the original test folder.

**Observed:**
- `Sync-Test.txt` remained available.
- `Sync-Failure-Test.txt` was now present online.

![Previously missing file successfully synchronized to OneDrive online](04-OneDrive-Sync-Restored.png)

**Verification:** The original file synchronized successfully after OneDrive was restarted. The result was confirmed directly in OneDrive online rather than relying only on the desktop sync indicator.

### 3. Confirm Automatic Startup After Restart

Restarted CLIENT1 and signed back in as Abel without manually launching OneDrive.

**Observed:**
- OneDrive started automatically.
- The OneDrive cloud icon appeared.
- The application reported that files were synced.

**Verification:** Automatic startup worked after a fresh Windows sign-in, confirming that the corrected startup configuration persisted.

## L1 Authorization & Escalation

Checking OneDrive status, reviewing running processes, and verifying file synchronization are appropriate L1 troubleshooting activities.

In a production environment, L1 would confirm whether the startup configuration was controlled by organizational policy before modifying it. A policy-enforced restriction, repeated authentication failure, unresolved synchronization errors, or suspected data loss would require further investigation or escalation.

The lab issue was resolved through a local startup configuration change. No organizational policy changes or escalation were required.

## ServiceNow Documentation

The incident was documented in ServiceNow as `INC0010030`, including three chronological internal work notes:

1. **Initial investigation:** Confirmed that the new file existed locally but was missing from OneDrive online.
2. **Root cause identified:** Found that OneDrive was not running and was disabled under Windows Startup apps.
3. **Resolution and verification:** Re-enabled OneDrive startup, restored synchronization, verified the missing file online, and confirmed automatic startup after restarting CLIENT1.

A customer-visible update informed Abel that synchronization had been restored and the previously missing file was available online.

![ServiceNow work notes and customer-visible update](05-ServiceNow-Work-Notes-and-Comments.png)

The incident was marked **Resolved**, with resolution notes documenting the corrective action and successful verification.

![Resolved ServiceNow incident with resolution information](06-ServiceNow-Resolution.png)

## Outcome

**Resolved and verified.** Microsoft OneDrive was disabled under Windows Startup apps and did not launch automatically after sign-in, preventing newly created files from synchronizing.

After restoring automatic startup and launching OneDrive, the previously missing file appeared online. A subsequent workstation restart confirmed that OneDrive started automatically and reported successful synchronization.
