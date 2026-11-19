
# Case 04 — Windows Printing Failure Due to Stopped Print Spooler

## Incident Summary

A user was unable to print a document from their Windows 11 workstation. The document opened normally, but attempting to print using Microsoft Print to PDF resulted in the following error:

> Your printer has experienced an unexpected configuration problem. (0x800706ba)

The issue was reproduced in a controlled lab by stopping the Windows Print Spooler service on CLIENT1.

**Environment**
- Windows 11 — Domain-joined workstation (CLIENT1)
- Domain: `techcorp.local`
- Affected account: `TECHCORP\abel.tuter`
- Printer: Microsoft Print to PDF
- Application: Notepad
- Windows service: Print Spooler

## Initial Triage & Basic Checks

The investigation focused on determining whether the issue involved the document, the selected printer, or the Windows printing system.

| Check | Finding |
|---|---|
| Reported issue | Unable to print a document |
| Affected workstation | CLIENT1 |
| Affected application | Notepad |
| Selected printer | Microsoft Print to PDF |
| Document access | Opened normally |
| Printing before the fault | Successful during baseline testing |
| Printing attempt | Failed with error `0x800706ba` |
| Printer status | Installed; displayed "Not connected" |

In a real support interaction, L1 would also ask when the problem began, whether printing fails from other applications, whether other printers or users are affected, and how the issue impacts the user's work. These additional checks were not independently performed in this lab.

Since the document opened normally and the printer was installed, the investigation proceeded to the Windows printing service.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports printing failure<br/>Microsoft Print to PDF"]

    B["Initial triage:<br/>What happens when printing?<br/>What is the exact error?<br/>When did it start?<br/>Are other printers or users affected?<br/>What is the business impact?"]

    C["Reproduce issue from Notepad<br/>Record error 0x800706ba"]

    D{"Microsoft Print to PDF<br/>listed in Windows?"}

    E["No → Check Windows printer feature<br/>and installation status"]

    F["Yes → Printer listed but unavailable<br/>Check Print Spooler status:<br/>Get-Service -Name Spooler"]

    G{"Spooler status?"}

    H["Running → Investigate other printing<br/>causes based on observed symptoms"]

    I["Stopped → Potential cause identified<br/>Check authorization to start service"]

    J{"L1 authorized to<br/>start the service?"}

    K["No → Escalate with error,<br/>service status and impact"]

    L["Yes → Start service with<br/>elevated permissions:<br/>Start-Service -Name Spooler"]

    M["Verify service is Running<br/>Get-Service -Name Spooler"]

    N{"Service running?"}

    O["No → Escalate with<br/>service-start failure"]

    P["Yes → Retry printing same<br/>Notepad document to PDF"]

    Q{"Printing successful?"}

    R["No → Investigate remaining issue<br/>or escalate with findings"]

    S["Yes → Open saved PDF<br/>Verify expected contents"]

    T["Document findings and verification<br/>Provide customer-visible update<br/>Update ServiceNow incident"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F --> G
    G -->|Running| H
    G -->|Stopped| I --> J
    J -->|No| K
    J -->|Yes| L --> M --> N
    N -->|No| O
    N -->|Yes| P --> Q
    Q -->|No| R
    Q -->|Yes| S --> T
```

**Troubleshooting note:** Initial triage questions and alternative branches illustrate realistic L1 decision-making, not additional actions performed in the lab. During controlled lab preparation, printing worked before the Print Spooler was stopped. The reproduced incident showed error `0x800706ba`, and `Get-Service -Name Spooler` confirmed the service was stopped. An elevated administrator session was used to start the service, its Running status was verified, and the same Notepad document was successfully printed to PDF. The saved PDF was opened to verify its contents. In production, L1 would follow organizational authorization requirements before changing service status.

## Investigation & Findings

### 1. Printing Failure

On CLIENT1, signed in as `TECHCORP\abel.tuter`, attempted to print the same Notepad document used during successful baseline testing.

**Document:** Case 04 — Printing Test

**Selected printer:** Microsoft Print to PDF

Windows displayed error `0x800706ba`, indicating that the RPC server was unavailable.

The document opened normally, but the printing attempt failed.

![Printing Failure](02-Printing-Failure.png)

### 2. Printer Status and Print Spooler Investigation

Opened Windows Settings and navigated to:

**Settings → Bluetooth & devices → Printers & scanners**

Microsoft Print to PDF was installed but displayed **Not connected**.

Checked the Print Spooler service using PowerShell:

```powershell
Get-Service -Name Spooler
```

**Finding:**

```text
Status   Name      DisplayName
------   ----      -----------
Stopped  Spooler   Print Spooler
```

The Print Spooler service was not running.

This finding was consistent with the printing failure and provided a specific issue to address before investigating unrelated causes such as printer drivers or installation.

![Print Spooler Stopped](03-Print-Spooler-Stopped.png)

## Resolution & Verification

In a production environment, starting or restarting a Windows service must follow organizational troubleshooting procedures and authorization requirements.

For this controlled lab, the Print Spooler service was started using administrator privileges.

### Corrective Action

On CLIENT1, opened an elevated PowerShell session and ran:

```powershell
Start-Service -Name Spooler
```

This started the existing Print Spooler service without changing its startup configuration.

### 1. Verify Print Spooler Service

Checked the service status again:

```powershell
Get-Service -Name Spooler
```

**Finding:**

```text
Status   Name      DisplayName
------   ----      -----------
Running  Spooler   Print Spooler
```

The service was running after the corrective action.

![Print Spooler Running](04-Print-Spooler-Running.png)

### 2. Verify Printing Functionality

Returned to Abel's account on CLIENT1 and repeated the printing test using the same Notepad document.

**Verification steps:**

1. Opened the original Case 04 — Printing Test document.
2. Selected Microsoft Print to PDF.
3. Printed the document.
4. Saved the generated file as `Case04-Printing-Restored.pdf`.
5. Opened the PDF and confirmed that the expected document contents were displayed correctly.

The printing error no longer appeared, and the document was successfully generated.

![Printing Restored](05-Printing-Restored.png)

**Result:** Printing functionality was restored after starting the Print Spooler service. The same document that previously failed to print was successfully generated and verified as a readable PDF.

The lab established that the stopped Print Spooler caused the observed printing failure. It did not investigate why the service originally stopped.

## ServiceNow Documentation

**Incident:** `INC0010017`  
**Caller:** Abel Tuter  
**Platform:** ServiceNow Personal Developer Instance  
**Record type:** Incident  
**Category:** Software / Application Error  
**Status:** Resolved

The incident was documented retrospectively in ServiceNow to demonstrate realistic L1 ticket handling, including internal work notes, customer-visible communication, and resolution details.

### 1. Incident Record

The incident records the printing failure affecting `TECHCORP\abel.tuter` on CLIENT1.

The initial description captures the user-facing error `0x800706ba`, the affected application, and the selected printer without prematurely identifying the stopped Print Spooler as the root cause.

![ServiceNow Incident INC0010017](01-ServiceNow-Incident.png)

### 2. Technician Work Notes & Customer Communication

**Internal Work notes**

The technician's documentation follows the actual investigation and corrective actions chronologically:

1. Reproduced the printing failure on CLIENT1 using `TECHCORP\abel.tuter`. The Notepad document opened normally, but Microsoft Print to PDF returned error `0x800706ba`.
2. Checked Windows Printers & scanners. Microsoft Print to PDF was installed but displayed "Not connected."
3. Checked the Print Spooler using `Get-Service -Name Spooler`. The service status was Stopped.
4. Started the Print Spooler in an elevated administrator session using `Start-Service -Name Spooler` and verified the service status changed to Running.
5. Retested the original Notepad document. Successfully generated `Case04-Printing-Restored.pdf` and opened the saved file to verify its contents.

**Customer-visible update**

A concise update was documented explaining that the Windows printing service had been restored and the original document was successfully printed to PDF.

The customer communication was simulated for the lab. No actual employee confirmation or production authorization is claimed.

![ServiceNow Work Notes and Customer Comments](06-ServiceNow-WorkNotes-And-Comments.png)

### 3. Incident Resolution

**Root cause:** The Windows Print Spooler service was stopped, preventing Microsoft Print to PDF from processing the print operation.

**Corrective action:** Started the Print Spooler service using administrator privileges and verified that its status changed to Running. No startup configuration changes were made.

**Verification:** Successfully printed the original Notepad document to `Case04-Printing-Restored.pdf`, opened the saved PDF, and confirmed that the expected contents were displayed. Error `0x800706ba` no longer appeared.

The incident was marked **Resolved** following successful technical verification in the controlled lab.

![ServiceNow Incident Resolution](07-ServiceNow-Resolution.png)
