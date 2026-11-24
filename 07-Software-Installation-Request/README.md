
# Case 07 — Software Installation Request: 7-Zip

## Service Request Summary

A user requested 7-Zip to extract ZIP files needed for work. When attempting to install the application on their Windows 11 workstation, Windows requested administrator credentials.

The request was reproduced in a controlled lab using a standard domain account. The application was installed using lab administrator credentials as part of a simulated approved software installation request.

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
| Authorization | Simulated lab authorization; no actual organizational approval obtained |

In a production environment, L1 would also confirm the requested software version, organizational approval, licensing requirements, and approved deployment method before proceeding.

The administrator-credential prompt was expected Windows security behaviour rather than a software malfunction. Therefore, the work was documented as a service request rather than a break/fix incident.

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

    T["Document installation and verification<br/>Complete ServiceNow fulfillment tasks<br/>Update requester and request status"]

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

**Workflow note:** Initial triage questions and alternative branches illustrate realistic L1 decision-making, not additional actions performed. In the controlled lab, 7-Zip was absent, the official installer triggered a UAC administrator credential prompt, and installation proceeded under simulated authorization using lab administrator credentials. The standard user retained their existing permissions. A ZIP file was created, extracted with 7-Zip, and its contents were successfully opened.

The ServiceNow request was documented retrospectively after the technical lab. The parent request displayed an Approved status, but no actual organizational or manager approval was obtained.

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

The initial installation attempt was cancelled without entering credentials.

**Finding:** Installing the application required elevated privileges.

This was an expected Windows security restriction, not an installation error.

![Administrator Credentials Required](02-Installation-Admin-Prompt.png)

## Resolution & Verification

In a production environment, software installations must follow the organization's approved software catalog, authorization process, and deployment procedures.

For this controlled lab, installation authorization was simulated. No actual organizational approval was obtained.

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

**Request:** `REQ0010001`  
**Requested Item:** `RITM0010001`  
**Assessment Task:** `SCTASK0010001`  
**Fulfillment Task:** `SCTASK0010002`  
**Requested for:** Abel Tuter  
**Platform:** ServiceNow Personal Developer Instance  
**Record type:** Software Installation / Service Request  
**Status:** Closed Complete

The request was documented retrospectively in ServiceNow to demonstrate a realistic L1 service-request workflow, including request submission, assessment, task assignment, installation documentation, customer-visible communication, and fulfillment completion.

### 1. Service Request Record

The software installation request was submitted through the Service Catalog using the **Install Software** catalog item.

**Request details**
- Requested software: 7-Zip
- Requested for: Abel Tuter
- Target workstation: CLIENT1
- Business purpose: Extract ZIP files required for work
- Quantity: 1

The parent request was recorded as `REQ0010001`, with the associated requested item `RITM0010001`.

![ServiceNow Software Request](01-ServiceNow-Request.png)

### 2. Request Assessment & Fulfillment

The software request generated two Catalog Tasks:

| Catalog Task | Assignment group | Purpose | Final status |
|---|---|---|---|
| `SCTASK0010001` | Field Services | Assess or Scope Task | Closed Complete |
| `SCTASK0010002` | Software | Provide requested service | Closed Complete |

The assessment task documented the software requirement, existing installation status, official installer source, and administrator credential requirement.

The fulfillment task was assigned to **ITIL User** and documented the installation and functional verification.

**Internal Work notes — SCTASK0010002**

1. Confirmed 7-Zip was not installed on CLIENT1.
2. Downloaded the Windows x64 installer from the official 7-Zip website. The initial installation attempt prompted for administrator credentials through UAC and was cancelled.
3. Completed installation using lab administrator credentials under simulated authorization. Abel's account remained a standard domain user.
4. Created `Department-Report.zip`, extracted it using 7-Zip, and verified that `Department-Report.txt` opened with the expected contents.
5. Confirmed installation and requested functionality were working in the controlled lab.

The task's Activity history recorded the technician notes and its final **Closed Complete** status.

![ServiceNow Fulfillment Work Notes](04-ServiceNow-Fulfillment-WorkNotes.png)

### 3. Customer-Visible Communication

A customer-visible update was documented on `RITM0010001`:

> 7-Zip has been installed on your workstation. We successfully tested extracting a ZIP file and opening its contents. Please let us know if you experience any issues using the application.

The update communicated the completed installation and verification in language appropriate for the requester.

This was simulated customer communication for the lab. It does not represent an actual conversation or independent confirmation from a real employee.

![ServiceNow Customer Update](05-ServiceNow-Customer-Update.png)

### 4. Service Request Completion

The assessment and installation Catalog Tasks were completed.

**Fulfillment summary**
- **Assessment:** Software requirement and installation prerequisites reviewed.
- **Installation:** 7-Zip installed using lab administrator credentials.
- **Verification:** ZIP archive extracted successfully; the extracted document opened with the expected contents.
- **User permissions:** Standard domain account retained; no permanent administrative access granted.
- **Requested Item:** `RITM0010001` — Closed Complete.
- **Parent Request:** `REQ0010001` — Closed Complete.

The parent request displayed **Approval: Approved** in ServiceNow. This reflects the status recorded by the catalog workflow and does not establish that a real organizational manager approved the installation. The technical work was performed under simulated lab authorization.

The completed request demonstrates service-request fulfillment rather than incident troubleshooting.

![ServiceNow Request Completed](06-ServiceNow-Request-Completed.png)
