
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
    A["User requests 7-Zip installation<br/>Windows asks for administrator credentials"]

    B["Initial triage:<br/>Confirm requester and workstation<br/>Which application is needed?<br/>What is the business purpose?<br/>How urgent is the request?<br/>Has installation been approved?"]

    C["Check Settings → Apps → Installed apps"]
    D{"7-Zip already installed?"}

    E["Help user locate and use<br/>the existing application"]

    F["7-Zip not installed<br/>Confirm installer source and requirements"]

    G["Launch official installer<br/>using standard user account"]

    H{"Administrator credentials required?"}

    I["Review installation method<br/>and organizational policy"]

    J["UAC requests administrator credentials<br/>Confirm elevated privileges are required"]

    K{"Software installation authorized?"}

    L["Do not bypass UAC<br/>Hold request or route for approval"]

    M["Controlled lab:<br/>Simulated approval<br/>Use lab administrator credentials"]

    N["Install 7-Zip<br/>Keep standard user privileges unchanged"]

    O{"Installation successful?"}

    P["Investigate installation error<br/>or escalate with findings"]

    Q["Create Department-Report.zip<br/>Extract using 7-Zip"]

    R{"Extraction successful?"}

    S["Investigate application<br/>or extraction issue"]

    T["Open extracted Department-Report.txt<br/>Verify expected contents"]

    U["Confirm user can perform requested task"]

    V["Document service request:<br/>Authorization, action, verification<br/>and customer-visible completion update"]

    A --> B --> C --> D
    D -->|Yes| E --> U
    D -->|No| F --> G --> H

    H -->|No| I --> K
    H -->|Yes| J --> K

    K -->|No| L
    K -->|Yes| M --> N --> O

    O -->|No| P
    O -->|Yes| Q --> R

    R -->|No| S
    R -->|Yes| T --> U --> V
```

**Workflow note:** The initial triage questions and alternative branches represent a realistic L1 service-request workflow; they are not claims that every question was asked or every branch was tested. In the controlled lab, 7-Zip was confirmed absent, the UAC credential prompt was reproduced, lab authorization was simulated, and installation was completed using administrator credentials. Successful extraction and file access were verified. ServiceNow documentation remains pending.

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
