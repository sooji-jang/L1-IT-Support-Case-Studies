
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
    A["User unable to print document"]
    B["Confirm error and selected printer"]
    C["Verify document opens normally"]
    D{"Printer installed?"}
    E["Investigate missing printer or driver"]
    F["Check printer status and reproduce error"]
    G["Check Print Spooler service"]
    H{"Print Spooler running?"}
    I["Investigate queue, driver or application"]
    J["Print Spooler stopped"]
    K["Start service using authorized admin access"]
    L["Verify Print Spooler is running"]
    M["Retest same document"]
    N{"Printing successful?"}
    O["Continue investigation or escalate"]
    P["Verify generated PDF opens correctly"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F --> G --> H
    H -->|Yes| I
    H -->|No| J --> K --> L --> M --> N
    N -->|No| O
    N -->|Yes| P
```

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
