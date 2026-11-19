
# Case 06 — Missing Mapped Drive Due to Group Policy Scope

## Incident Summary

A user reported that their department network drive was missing from File Explorer on their Windows 11 workstation. The user normally accessed shared department files through drive S:.

The issue was reproduced in a controlled lab by linking the drive-mapping Group Policy Object (GPO) to an Organizational Unit (OU) that did not contain the affected user's account.

**Environment**
- Windows Server 2022 — Active Directory and Group Policy (DC1)
- Windows 11 — Domain-joined workstation (CLIENT1)
- Domain: `techcorp.local`
- Affected account: `TECHCORP\abel.tuter`
- User OU: `HR`
- GPO: `Lab-Department-Drive-Mapping`
- Initially linked OU: `Lab-DriveMapping`
- Shared folder: `\\WIN-2OHH0UDL9CT\Department`
- Expected mapped drive: `Department (S:)`
- Ticketing platform: ServiceNow
- Incident: `INC0010019`

## Initial Triage & Basic Checks

The investigation focused on determining whether the issue involved access to the shared folder or the automatic drive mapping.

| Check | Finding |
|---|---|
| Reported issue | Department network drive missing |
| Affected workstation | CLIENT1 |
| Expected drive | Department (S:) |
| File Explorer | S: not displayed |
| Direct UNC path access | Successful |
| Shared document | `Test-Report.txt` accessible |
| Applied user GPOs | Drive-mapping GPO not listed |

In a real support interaction, additional questions would establish when the drive disappeared, whether other users were affected, whether the user had recently changed computers or departments, and the business impact.

Because the shared folder was accessible directly, the investigation focused on the drive-mapping configuration and Group Policy application.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports Department S: drive missing"]

    B["Initial triage:<br/>Which drive and workstation?<br/>When was it last available?<br/>Are other users affected?<br/>Can work continue without it?<br/>What is the business impact?"]

    C["Check File Explorer → This PC<br/>Confirm S: drive is missing"]

    D["Test direct shared-folder access:<br/>\\WIN-2OHH0UDL9CT\Department"]

    E{"Shared folder accessible?"}

    F["No → Investigate network connectivity,<br/>share availability and permissions"]

    G["Yes → Share accessible<br/>Focus on drive-mapping configuration"]

    H["Check applied user policies:<br/>gpresult /scope user /r"]

    I{"Drive-mapping GPO applied?"}

    J["Yes → Check drive-map preference,<br/>item-level targeting and drive-letter conflicts"]

    K["No → Compare user's OU in ADUC<br/>with GPO links in GPMC"]

    L{"GPO linked within<br/>user's applicable OU scope?"}

    M["Yes → Check security filtering,<br/>inheritance and policy processing<br/>Escalate if required"]

    N["No → Root cause identified:<br/>User in HR OU<br/>GPO linked to Lab-DriveMapping OU"]

    O{"Authorized to modify<br/>GPO scope?"}

    P["No → Escalate with user impact,<br/>gpresult findings and OU mismatch"]

    Q["Yes → Authorized lab correction:<br/>Link existing GPO to HR OU<br/>Preserve security-group targeting"]

    R["Run gpupdate /force<br/>Sign out and sign back in"]

    S["Verify GPO application:<br/>gpresult /scope user /r"]

    T{"GPO applied and<br/>S: drive available?"}

    U["No → Investigate remaining failure<br/>or escalate with evidence"]

    V["Yes → Open Department S:<br/>Verify Test-Report.txt is accessible"]

    W["Confirm user-facing resolution<br/>Document findings, actions and verification<br/>Update ServiceNow ticket"]

    A --> B --> C --> D --> E

    E -->|No| F
    E -->|Yes| G --> H --> I

    I -->|Yes| J
    I -->|No| K --> L

    L -->|Yes| M
    L -->|No| N --> O

    O -->|No| P
    O -->|Yes| Q --> R --> S --> T

    T -->|No| U
    T -->|Yes| V --> W
```

**Troubleshooting note:** Initial triage questions and alternative branches illustrate realistic L1 decision-making; they do not imply every branch was tested. In the lab, Department (S:) was missing, direct UNC access worked, and `gpresult` confirmed the drive-mapping GPO was not applied.

Investigation identified that Abel belonged to the HR OU while the GPO was linked to the Lab-DriveMapping OU. During lab preparation, a missing drive-mapping preference was corrected before the final scope-related failure was reproduced.

The controlled administrator correction linked the existing GPO to the HR OU. After Group Policy refresh and a new sign-in, the GPO applied, S: appeared, and `Test-Report.txt` was accessible. In production, an L1 technician would escalate unauthorized GPO changes.

## Investigation & Findings

### 1. Missing Mapped Drive

On CLIENT1, signed in as `TECHCORP\abel.tuter`, opened:

**File Explorer → This PC**

The expected Department (S:) network drive was missing.

![Missing Mapped Drive](02-Missing-Mapped-Drive.png)

### 2. Verify Shared Folder Access

Entered the Department shared folder's UNC path directly in File Explorer:

```text
\\WIN-2OHH0UDL9CT\Department
```

**Findings:**
- The shared folder opened successfully.
- `Test-Report.txt` was visible and accessible.

This indicated that the user could access the shared resource even though the drive mapping was missing.

The investigation proceeded to Group Policy application rather than changing share or NTFS permissions.

### 3. Check Applied Group Policy Objects

On CLIENT1, opened Command Prompt using Abel's account and ran:

```cmd
gpresult /r
```

Reviewed:

**USER SETTINGS → Applied Group Policy Objects**

**Findings:**
- `Company Security Policy` was listed.
- `Lab-Department-Drive-Mapping` was not listed.

This confirmed that the drive-mapping GPO was not applying to Abel's user session.

![Drive-Mapping GPO Not Applied](03-GPO-Not-Applied.png)

### 4. Investigate GPO Scope

On DC1, opened Group Policy Management:

```cmd
gpmc.msc
```

Reviewed the **Scope** tab for:

`Lab-Department-Drive-Mapping`

**Findings:**
- Abel's account was located in the `HR` OU.
- The GPO was linked to the separate `Lab-DriveMapping` OU.
- The GPO was not linked to `HR`.

The drive-mapping preference was also checked during lab preparation. When it was found missing, the S: mapping was created and verified in the GPO.

The policy was refreshed while the GPO remained linked only to `Lab-DriveMapping`. Abel still did not receive the policy, and S: remained missing.

This confirmed that the OU scope mismatch was preventing the configured user policy from applying to Abel.

![GPO Scope Mismatch](04-GPO-Scope-Mismatch.png)

## Resolution & Verification

In a production environment, an L1 technician would document the Group Policy findings and escalate the required GPO scope change to the team authorized to manage Group Policy.

For this controlled lab, the correction was performed using administrator privileges. No production change authorization was obtained.

### Corrective Action

On DC1:

1. Confirmed the GPO contained the drive-mapping preference:
   - Action: Update
   - Location: `\\WIN-2OHH0UDL9CT\Department`
   - Drive letter: S:
   - Label: Department
2. Configured item-level targeting for `SJ_Department_Read`.
3. Opened Group Policy Management.
4. Right-clicked the `HR` OU.
5. Selected **Link an Existing GPO**.
6. Linked `Lab-Department-Drive-Mapping` to `HR`.

Abel's account remained in the HR OU. No changes were made to the shared folder's existing permissions.

Item-level targeting limited the mapping preference to members of the designated AD group; actual file access remained governed by share and NTFS permissions.

### 1. Verify Group Policy Application

On CLIENT1, refreshed Group Policy:

```cmd
gpupdate /force
```

Signed out and signed back in as `TECHCORP\abel.tuter`.

Then ran:

```cmd
gpresult /scope user /r
```

**Finding:** `Lab-Department-Drive-Mapping` appeared under Applied Group Policy Objects.

![GPO Successfully Applied](05-GPO-Applied.png)

### 2. Verify Mapped Drive Access

Opened:

**File Explorer → This PC → Department (S:)**

**Findings:**
- Department (S:) appeared in File Explorer.
- The mapped drive opened successfully.
- `Test-Report.txt` was accessible.
- The document opened and displayed the expected contents.

![Mapped Drive Restored](06-Mapped-Drive-Restored.png)

**Result:** The missing mapped drive was restored after the GPO was linked to Abel's OU. The user policy applied successfully, and Abel could access the existing department files through drive S:.

## ServiceNow Documentation

**Incident:** `INC0010019`  
**Caller:** Abel Tuter  
**Category:** Network  
**Affected workstation:** CLIENT1  
**Assigned technician:** ITIL User  
**Final state:** Resolved  
**Platform:** ServiceNow Personal Developer Instance

The incident was documented retrospectively to demonstrate realistic L1 Service Desk ticket ownership, troubleshooting documentation, customer communication, escalation judgment, and resolution verification.

### 1. Incident Creation & Assignment

Created an incident for the reported missing Department (S:) network drive.

**Short description:**

`Department (S:) mapped drive missing on CLIENT1`

**Initial incident description:**

> User reports that the Department (S:) network drive is missing from File Explorer on CLIENT1.
>
> The drive is normally used to access shared department files. The user requests assistance restoring the mapped drive.
>
> Initial investigation is required to determine whether the issue involves network connectivity, shared-folder access, permissions, or drive-mapping configuration.

The incident was assigned to ITIL User and moved to **In Progress** for investigation.

The initial description deliberately focused on the user-reported symptom rather than revealing the root cause before troubleshooting.

![ServiceNow Opening Incident](01-ServiceNow-Incident.png)

### 2. Technician Work Notes & Customer Communication

The investigation and corrective actions were documented in the incident's internal Work notes.

**Internal Work notes — INC0010019**

1. Confirmed Department (S:) was missing from File Explorer on CLIENT1 while signed in as `TECHCORP\abel.tuter`.

2. Tested direct access to `\\WIN-2OHH0UDL9CT\Department`. Shared folder opened successfully, and `Test-Report.txt` was accessible.

3. Ran `gpresult /r` and reviewed applied user policies. `Company Security Policy` was listed, but `Lab-Department-Drive-Mapping` was not applied.

4. Reviewed Active Directory and Group Policy on DC1. Confirmed Abel's account was in the HR OU while `Lab-Department-Drive-Mapping` was linked only to the Lab-DriveMapping OU. During lab preparation, corrected a missing drive-mapping preference; the scope mismatch remained reproducible.

5. Performed a controlled administrator correction by linking the existing GPO to the HR OU while retaining security-group targeting. In production, this change would require authorization or escalation to the Group Policy administration team.

6. Ran `gpupdate /force` and signed out and back in. Confirmed the drive-mapping GPO appeared in `gpresult /scope user /r`.

7. Verified Department (S:) appeared in File Explorer and opened successfully. `Test-Report.txt` was accessible and displayed the expected contents.

These notes recorded the investigation sequence, observed findings, administrator correction, and verification without presenting the lab change as an ordinary unrestricted L1 action.

**Customer-visible update — Additional comments**

> The Department (S:) network drive has been restored on your workstation. We verified that the drive appears in File Explorer and that the shared files can be opened successfully.
>
> Please let us know if you experience any further issues accessing the drive.

The customer-visible message explained the outcome without unnecessary technical details.

This communication was documented as part of the simulated lab workflow; it was not an actual conversation with an employee.

![ServiceNow Work Notes and Customer Comments](07-ServiceNow-WorkNotes-And-Comments.png)

### 3. Incident Resolution

After documenting the completed investigation and verification, the incident was moved to **Resolved**.

**Resolution summary**

**Root cause:** The `Lab-Department-Drive-Mapping` GPO was linked to the `Lab-DriveMapping` OU rather than the affected user's `HR` OU, preventing the drive-mapping policy from applying.

**Resolution:** Linked the existing GPO to the HR OU using administrator privileges in the controlled lab, retaining the configured security-group targeting. Refreshed Group Policy and signed out and back in.

**Verification:** Confirmed the GPO appeared in the applied user policies, Department (S:) was restored in File Explorer, and `Test-Report.txt` opened successfully from the mapped drive.

The incident was resolved based on direct verification using Abel's lab account. No separate confirmation from a real employee was obtained.

**L1 authorization boundary:** In production, changes to GPO scope would require appropriate authorization or escalation. The administrator correction in this case was performed solely in the controlled lab.

![ServiceNow Incident Resolution](08-ServiceNow-Resolution.png)
