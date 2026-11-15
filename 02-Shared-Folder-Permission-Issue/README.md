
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
    A["User cannot save changes to shared file"]
    B["Confirm shared folder connectivity"]
    C{"Folder accessible?"}
    D["Investigate network path and SMB connectivity"]
    E["Test file read access"]
    F{"File opens successfully?"}
    G["Investigate file access restrictions"]
    H["Attempt to modify and save file"]
    I{"Save successful?"}
    J["Investigate other reported symptoms"]
    K["Check NTFS Effective Access"]
    L["Read allowed; Modify not allowed"]
    M["Check AD security-group membership"]
    N["Read group present; Modify group missing"]
    O["Verify authorization for access change"]
    P["Add user to Modify security group"]
    Q["Refresh Windows sign-in session"]
    R["Retest file modification"]
    S["Save successful and changes verified"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| E --> F
    F -->|No| G
    F -->|Yes| H --> I
    I -->|Yes| J
    I -->|No| K --> L --> M --> N --> O --> P --> Q --> R --> S
```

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
