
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

In a real support interaction, additional questions would establish when the drive disappeared, whether other users were affected, and whether the user had recently changed computers or departments.

Because the shared folder was accessible directly, the investigation focused on the drive-mapping configuration and Group Policy application.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports missing Department S: drive"]
    B["Confirm affected user, device and drive"]
    C["Check mapped drives in File Explorer"]
    D{"S: drive present?"}
    E["Investigate other reported access issues"]
    F["Test direct access using UNC path"]
    G{"Shared folder accessible?"}
    H["Investigate network or file permissions"]
    I["Check applied user policies with gpresult"]
    J{"Drive-mapping GPO applied?"}
    K["Investigate mapping configuration and targeting"]
    L["Check user OU and GPO link location"]
    M["Verify drive-mapping preference exists"]
    N["Confirm GPO scope excludes user"]
    O["Authorized GPO link correction"]
    P["Refresh policy and user session"]
    Q["Verify GPO is applied"]
    R["Confirm S: drive appears"]
    S["Open shared file and verify access"]

    A --> B --> C --> D
    D -->|Yes| E
    D -->|No| F --> G
    G -->|No| H
    G -->|Yes| I --> J
    J -->|Yes| K
    J -->|No| L --> M --> N --> O --> P --> Q --> R --> S
```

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

For this controlled lab, the correction was performed using administrator privileges.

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

*Pending — ServiceNow developer instance unavailable.*

The opening incident, technician work notes, customer-visible update, escalation or authorization details, and resolution record will be added when the instance is available.
