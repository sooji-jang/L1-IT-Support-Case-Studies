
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

In a real support interaction, additional questions would establish whether printing fails from other applications, whether other users are affected, and when the problem began. These were not independently tested in this lab.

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

    T["Confirm resolution with user<br/>Document findings and actions<br/>Update ServiceNow ticket"]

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

**Troubleshooting note:** Initial triage questions and alternative branches illustrate realistic L1 decision-making; they do not imply that every branch was tested. In the lab, printing failed with error `0x800706ba`, Microsoft Print to PDF was present but unavailable, and the Print Spooler was confirmed Stopped. The service was started using an elevated administrator session, its Running status was verified, and the same Notepad document was successfully printed to PDF. The PDF was opened to confirm its contents. In production, service changes require appropriate authorization. ServiceNow documentation remains pending.

**Troubleshooting note:** Initial triage questions and alternative branches represent realistic L1 decision-making, not additional tests performed in the lab. During controlled lab preparation, printing worked before the Print Spooler was stopped. The reproduced incident showed error `0x800706ba`, and `Get-Service -Name Spooler` confirmed the service was stopped. An elevated administrator session was used to start the service, its Running status was verified, and printing the same Notepad document to PDF succeeded. The saved PDF was opened to verify its contents. In a production environment, L1 would follow organizational authorization requirements before restarting services. ServiceNow documentation remains pending.

## Investigation & Findings

### 1. Printing Failure

On CLIENT1, signed in as `TECHCORP\abel.tuter`, attempted to print the same Notepad document used during the successful baseline test.

**Document:** Case 04 — Printing Test

**Selected printer:** Microsoft Print to PDF

Windows displayed error `0x800706ba`, indicating that the RPC server was unavailable.

The document could be opened normally, but the printing attempt failed.

![Printing Failure](02-Printing-Failure.png)

### 2. Printer Status and Print Spooler Investigation

Opened Windows Settings and navigated to:

**Settings → Bluetooth & devices → Printers & scanners**

Microsoft Print to PDF was installed but displayed a status of **Not connected**.

Next, checked the Print Spooler service using PowerShell:

```powershell
Get-Service -Name Spooler
```

**Finding:**

```text
Status   Name      DisplayName
------   ----      -----------
Stopped  Spooler   Print Spooler
```

This confirmed that the Print Spooler service was not running.

The stopped service was consistent with the printing error, providing a specific cause to address before investigating printer drivers or reinstalling the printer.

![Print Spooler Stopped](03-Print-Spooler-Stopped.png)

## Resolution & Verification

In a production environment, restarting a Windows service would be performed according to the organization's approved troubleshooting procedures and access requirements.

For this controlled lab, the Print Spooler service was started using administrator privileges.

### Corrective Action

On CLIENT1, opened elevated PowerShell and ran:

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
5. Opened the PDF and confirmed the expected document contents were displayed correctly.

The printing error no longer appeared, and the document was successfully generated.

![Printing Restored](05-Printing-Restored.png)

**Result:** Printing functionality was restored after starting the Print Spooler service. The same document that previously failed to print was successfully generated and verified as a readable PDF.

## ServiceNow Documentation

*Pending — ServiceNow developer instance unavailable.*

The opening incident, technician work notes, customer-visible update, and resolution record will be added when the instance is available.
