
# Case 02 — Shared Folder Permission Issue

## Incident Summary

A user was able to access a department shared folder and open files but could not save changes to an existing document.

The issue was reproduced using a domain account with Read access to the shared folder but without the permissions required to modify files.

**Environment**
- Windows Server 2022 — Active Directory Domain Services and SMB file sharing
- Windows 11 — Domain-joined workstation (CLIENT1)
- Domain: `techcorp.local`
- Affected account: `TECHCORP\abel.tuter`
- Shared folder: `\\WIN-2OHH0UDL9CT\Department`
- Test file: `Test-Report.txt`

## Initial Triage & Basic Checks

The investigation focused on determining whether the issue involved network connectivity, access to the shared folder, or insufficient file permissions.

| Check | Finding |
|---|---|
| Affected resource | Department shared folder |
| Affected account | `TECHCORP\abel.tuter` |
| SMB connectivity | TCP port 445 reachable |
| Shared folder access | Successful |
| File read access | Successful |
| File modification | Unable to save changes to the original file |

Since the user could access the shared folder and read the file, the investigation focused on file permissions rather than general network connectivity.


## Troubleshooting Flow

```mermaid
flowchart TD
    A["User can open shared document<br/>but cannot save changes"]

    B["Initial triage:<br/>Which file and shared folder?<br/>What happens when saving?<br/>When did the issue start?<br/>Are other files or users affected?<br/>Is edit access expected?<br/>What is the business impact?"]

    C["Test shared folder access:<br/>\\WIN-2OHH0UDL9CT\Department"]

    D{"Can user access<br/>the shared file?"}

    E["No → Investigate network access,<br/>share availability and permissions"]

    F["Yes → Reproduce file<br/>modification and save failure"]

    G["Check SMB share permissions<br/>and NTFS Effective Access"]

    H{"SMB share permissions<br/>allow modification?"}

    I["No → Review share permissions<br/>and required access authorization<br/>Escalate if necessary"]

    J["Yes → Check NTFS Effective Access<br/>for affected user"]

    K{"NTFS Modify access<br/>granted?"}

    L["Yes → Check file-specific restrictions<br/>and other causes of save failure"]

    M["No → Read access confirmed<br/>Modify access missing"]

    N["Inspect AD security group<br/>membership in ADUC"]

    O{"User belongs to required<br/>Modify group?"}

    P["Yes → Review group-based permissions<br/>and current sign-in token"]

    Q["No → User belongs to<br/>SJ_Department_Read only"]

    R{"Modification access<br/>approved and authorized?"}

    S["No → Request approval or<br/>escalate with permission findings"]

    T["Yes → Controlled administrator action:<br/>Add user to SJ_Department_Modify"]

    U["Sign out and sign back in<br/>to refresh group membership token"]

    V["Retry editing and saving<br/>Test-Report.txt"]

    W{"Changes save successfully<br/>and remain after reopening?"}

    X["No → Investigate remaining access issue<br/>or escalate with evidence"]

    Y["Yes → Confirm file modification<br/>and access restored"]

    Z["Document findings, authorized action,<br/>verification and user update<br/>ServiceNow documentation pending"]

    A --> B --> C --> D

    D -->|No| E
    D -->|Yes| F --> G --> H

    H -->|No| I
    H -->|Yes| J --> K

    K -->|Yes| L
    K -->|No| M --> N --> O

    O -->|Yes| P
    O -->|No| Q --> R

    R -->|No| S
    R -->|Yes| T --> U --> V --> W

    W -->|No| X
    W -->|Yes| Y --> Z
```

**Troubleshooting note:** Initial triage questions and alternative branches illustrate realistic L1 decision-making, not additional tests performed during the lab. In the controlled lab, the user could access and read `Test-Report.txt` but could not modify and save it. SMB share permissions were checked, and NTFS Effective Access showed Read access without Modify access. AD investigation confirmed membership in `SJ_Department_Read` but not `SJ_Department_Modify`. After a controlled, authorized lab group-membership change and a fresh sign-in, the user successfully edited, saved, and reopened the document. In production, L1 must verify identity, access entitlement, and organizational authorization before making permission changes. ServiceNow documentation remains pending.

## Investigation & Findings

### 1. File Modification Failure

On CLIENT1, accessed the Department shared folder using `TECHCORP\abel.tuter`.

The account could open and read `Test-Report.txt` but could not save modifications to the original shared file.

This indicated that file access was available, but the permissions required to save changes were insufficient.

![02-Shared-Folder-Permission-Issue](02-Shared-Folder-Permission-Issue.png)

### 2. NTFS Effective Access

On the Windows Server, opened the Department folder's advanced security settings:

**Folder Properties → Security → Advanced → Effective Access**

Selected `TECHCORP\abel.tuter` and reviewed the effective permissions.

**Findings:**
- Read access was allowed.
- Write and Modify permissions were not available.

This confirmed that the account lacked sufficient NTFS permissions to modify the file.

![NTFS Effective Access](03-NTFS-Effective-Access.png)

### 3. Active Directory Group Membership

Opened Active Directory Users and Computers (`dsa.msc`) and reviewed:

**User Properties → Member Of**

The account belonged to `SJ_Department_Read` but was not a member of `SJ_Department_Modify`.

The folder was configured with separate security groups for Read and Modify access.

This explained why the account could read the file but could not save changes.

![AD Group Membership](04-AD-Group-Membership.png)

## Resolution & Verification

In a production environment, membership changes that grant additional file access must be authorized by the appropriate resource owner or through the organization's access approval process.

For this controlled lab, the required access change was performed through the existing AD security group.

### Corrective Action

On DC1, opened Active Directory Users and Computers and added `TECHCORP\abel.tuter` to `SJ_Department_Modify`.

The existing `SJ_Department_Read` membership was retained.

No direct user permissions were added to the folder, and the existing share and NTFS permission assignments were left unchanged.

### Verification

On CLIENT1:

1. Signed out and signed back in as `TECHCORP\abel.tuter` to refresh group membership.
2. Opened `Test-Report.txt` from the Department shared folder.
3. Added a modification test identifying the account and the save operation.
4. Saved the file.
5. Closed and reopened the original file to verify that the changes were retained.

![Successful File Modification](05-Successful-File-Modification.png)

**Result:** Abel was able to modify and save the shared file successfully after the AD security-group membership change.

## ServiceNow Documentation

*Pending — ServiceNow developer instance unavailable.*

The opening incident, technician work notes, customer-visible update, and resolution record will be added when the instance is available.
