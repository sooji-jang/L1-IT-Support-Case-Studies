
# Case 05 — Software Installation Request: 7-Zip

## Service Request Summary

A user requested 7-Zip to extract ZIP files needed for work. When attempting to install the application on their Windows 11 workstation, Windows requested administrator credentials.

The request was reproduced in a controlled lab using a standard domain account. The application was installed using administrator credentials as part of a simulated approved software installation request.

**Environment**
- Windows 11 — Domain-joined workstation (CLIENT1)
- Domain: `techcorp.local`
- Requesting user: `TECHCORP\abel.tuter`
- Application: 7-Zip
- Installer source: Official 7-Zip website
- Security control: Windows User Account Control (UAC)
- Request type: Software Installation / Service Request

## Initial Triage & Basic Checks

The initial assessment focused on identifying the requested software, confirming its purpose, checking whether it was already installed, and determining the authorization required.

| Check | Finding |
|---|---|
| User request | Install 7-Zip |
| Business requirement | Extract ZIP files for work |
| Target workstation | CLIENT1 |
| Existing installation | 7-Zip not installed |
| Installer source | Official 7-Zip website |
| Installation attempt | Administrator credentials requested |
| Authorization | Simulated approval in controlled lab |

In a production environment, L1 would also confirm the requested software version, organizational approval, licensing requirements, and approved deployment method before proceeding.

The administrator-credential prompt was expected Windows security behaviour rather than a software malfunction.


## Service Request Workflow

```mermaid
flowchart TD
    A["User requests 7-Zip<br/>to extract work-related ZIP files"]

    B["Initial triage:<br/>Which software and why?<br/>Is it already installed?<br/>Is the request urgent?<br/>Is the software approved?"]

    C["Check installed applications<br/>on CLIENT1"]

    D{"7-Zip installed?"}

    E["Yes → Help user locate 7-Zip<br/>and test file extraction"]

    F["No → Confirm approved software,<br/>official source and installation requirements"]

    G{"Installation authorized?"}

    H["No → Hold request<br/>Obtain approval or escalate"]

    I["Yes → Launch installer<br/>using standard user account"]

    J{"Administrator credentials required?"}

    K["No → Install using<br/>approved standard procedure"]

    L["Yes → UAC prompts for<br/>administrator credentials"]

    M["Use authorized administrator<br/>credentials for installation<br/>Do not grant permanent admin access"]

    N{"Installation successful?"}

    O["No → Document error<br/>Troubleshoot or escalate"]

    P["Yes → Create test ZIP<br/>Extract using 7-Zip"]

    Q{"Extracted file opens correctly?"}

    R["No → Investigate extraction failure<br/>or escalate with findings"]

    S["Yes → Verify requested<br/>functionality is working"]

    T["Document request, authorization,<br/>installation and verification<br/>Update ServiceNow"]

    A --> B --> C --> D

    D -->|Yes| E --> S
    D -->|No| F --> G

    G -->|No| H
    G -->|Yes| I --> J

    J -->|No| K --> N
    J -->|Yes| L --> M --> N

    N -->|No| O
    N -->|Yes| P --> Q

    Q -->|No| R
    Q -->|Yes| S --> T
```

**Workflow note:** Initial triage questions and alternative branches illustrate realistic L1 decision-making, not additional actions performed. In the controlled lab, 7-Zip was absent, the official installer triggered a UAC administrator credential prompt, and installation proceeded under simulated authorization using administrator credentials. The standard user retained their existing permissions. A ZIP file was created, extracted with 7-Zip, and its contents were successfully opened. Actual organizational approval was not obtained, and ServiceNow documentation remains pending.

## Investigation & Findings

### 1. Software Availability Check

On CLIENT1, signed in as `TECHCORP\abel.tuter`, checked:

**Settings → Apps → Installed apps**

Searched for `7-Zip`.

**Finding:** The application was not installed.

This confirmed that a new installation was required to fulfill the request.

### 2. Administrator Authorization Required

Downloaded the Windows x64 `.exe` installer from the official 7-Zip website.

Attempted to launch the installer using Abel's standard domain account.

Windows User Account Control requested administrator credentials before allowing the installation to proceed.

The installation attempt was cancelled without entering credentials.

**Finding:** Installing the application required elevated privileges.

This was an expected security restriction, not an installation error.

![Administrator Credentials Required](02-Installation-Admin-Prompt.png)

## Resolution & Verification

In a production environment, software installations must follow the organization's approved software catalog, authorization process, and deployment procedures.

For this controlled lab, installation authorization was simulated. No real organizational approval was obtained or represented.

### 1. Install the Application

On CLIENT1:

1. Confirmed that 7-Zip was not already installed.
2. Used the installer downloaded from the official 7-Zip website.
3. Entered lab administrator credentials at the UAC prompt.
4. Completed installation using the default installation location.

The installation completed successfully.

Abel's account remained a standard domain user. No permanent administrator privileges were granted.

### 2. Verify Application Functionality

Created a test document named:

`Department-Report.txt`

Compressed the document into:

`Department-Report.zip`

Then, using Abel's account:

1. Right-clicked `Department-Report.zip`.
2. Selected **7-Zip → Extract to "Department-Report\\"**.
3. Confirmed the extracted folder was created.
4. Opened the extracted `Department-Report.txt`.
5. Verified that the document contained the expected text.

**Finding:** 7-Zip successfully extracted the ZIP archive, and Abel could access the extracted document.

![7-Zip Extraction Verified](03-7Zip-Extraction-Verified.png)

**Result:** The software installation request was fulfilled. 7-Zip was installed successfully, and the user was able to extract and open a test document without requiring permanent administrator privileges.

## ServiceNow Documentation

*Pending — ServiceNow developer instance unavailable.*

The service request record, request details, authorization documentation, technician work notes, customer-visible update, and completion record will be added when the instance is available.
