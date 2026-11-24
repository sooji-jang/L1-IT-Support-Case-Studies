
# Case 01 — Windows Workstation Setup & Provisioning

**Request:** Simulated new-employee workstation provisioning  
**Status:** Completed  
**Environment:** Windows 11 Pro (ONBOARD01) · Windows Server 2022 (DC1) · Active Directory Domain Services · VirtualBox  
**Lab user:** Carla Humble — Operations (`TECHCORP\carla.humble`)  
**Outcome:** Domain-joined workstation configured; employee sign-in and baseline readiness verified

## Service Request Summary

A new employee, **Carla Humble (Operations)**, requires a Windows 11 workstation prepared for her first day. The assigned workstation, **ONBOARD01**, needs to be joined to the `techcorp.local` domain, configured for standard-user access, and checked for basic operational readiness.

The objective was to prepare the workstation, verify domain authentication and required configuration, and confirm that the employee could access domain resources.

## Initial Assessment & Provisioning Requirements

| Requirement / Check | Lab Finding |
|---|---|
| Who is the workstation assigned to? | Carla Humble — Operations. |
| What device requires provisioning? | ONBOARD01 — Windows 11 Pro. |
| Which domain should the device join? | `techcorp.local`, managed by DC1. |
| Does the employee already have an AD account? | No matching account was found before provisioning. |
| What access level is required? | Standard domain user without local administrator privileges. |
| What must be verified before completion? | Domain sign-in, Group Policy, updates, device status, endpoint protection, and domain resource access. |

In production, L1 would also confirm the approved onboarding request, employee start date, device assignment, and any department-specific requirements before provisioning. These administrative approvals were not performed in the lab.

## Provisioning & Verification

### 1. Configure and Join the Workstation

Installed Windows 11 Pro, configured the computer name as `ONBOARD01`, and established network connectivity to the domain controller.

Verified Active Directory DNS discovery using DC1 (`192.168.56.106`) before joining the workstation to `techcorp.local`.

After restarting, confirmed domain membership in Windows System Properties and verified that the `ONBOARD01` computer account appeared in Active Directory.

![ONBOARD01 domain membership verified](01-Domain-Join-Verified.png)

**Verification:** ONBOARD01 successfully joined the domain and was registered as a computer account in Active Directory.

### 2. Create the Employee Account and Verify Sign-In

Searched Active Directory for an existing Carla Humble account before creating `carla.humble` in the default **Users** container.

Configured the account to require a password change at first sign-in.

Signed in to ONBOARD01 using Carla's domain credentials and verified the session with:

```cmd
whoami
hostname
```

**Observed:**
- `whoami`: `techcorp\carla.humble`
- `hostname`: `ONBOARD01`

![Employee domain sign-in verified on ONBOARD01](02-Domain-User-Sign-In-Verified.png)

Checked local Administrators membership using `net localgroup Administrators` and verified Carla's domain group membership using `net user carla.humble /domain`.

**Finding:** Carla belonged to **Domain Users** and was not a member of the workstation's local Administrators group. The account had standard-user access.

### 3. Verify Group Policy Application

Checked the Group Policy results for both the employee and workstation.

**User policy:**

```cmd
gpresult /scope user /r
```

**Observed:** `Company Security Policy`

**Computer policy:**

```cmd
gpresult /scope computer /r
```

**Observed:** `Default Domain Policy`

![User Group Policy application verified](03-Group-Policy-Verified.png)

**Verification:** Both user-side and computer-side Group Policy results showed applied domain policies. These checks confirmed policy application, not the effectiveness of every individual setting.

### 4. Check Windows Updates and Device Status

Opened Windows Update and confirmed the workstation reported **"You're up to date."**

Reviewed Device Manager for warning symbols and unknown devices. No device warnings or unknown devices were observed.

![Windows Update status verified](04-Windows-Update-Verified.png)

**Verification:** Windows Update reported no outstanding updates, and Device Manager showed no immediately visible device errors.

### 5. Verify Endpoint Protection

Checked Microsoft Defender Antivirus status using PowerShell:

```powershell
Get-MpComputerStatus | Select-Object AMRunningMode, AntivirusEnabled, RealTimeProtectionEnabled
```

**Observed:**

| Setting | Result |
|---|---|
| AMRunningMode | Normal |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | True |

![Microsoft Defender protection status verified](05-Endpoint-Security-Verified.png)

**Verification:** Microsoft Defender Antivirus was operating normally with real-time protection enabled.

### 6. Confirm Domain Resource Access and User Profile

Signed in as Carla and successfully accessed:

`\\techcorp.local\SYSVOL`

Also verified that Windows created Carla's user profile under `C:\Users`.

**Verification:** The employee's domain session could access the SYSVOL share, and the local Windows user profile was created successfully.

## L1 Authorization & Escalation

In a production environment, workstation provisioning must follow an approved onboarding request and the organization's device deployment, account management, and security procedures.

L1 may perform workstation configuration, domain joining, user-account checks, and readiness verification when the necessary permissions are delegated. Account creation or changes to organizational policies may require another authorized team.

Domain-join failures, missing required Group Policy, security compliance issues, or insufficient administrative permissions would require further investigation or escalation.

This lab used administrator access within the test environment. No production authorization, physical device deployment, or employee handoff was performed.

## Outcome

**Workstation provisioning completed and verified in the lab.**

ONBOARD01 was successfully joined to `techcorp.local`, and Carla Humble signed in using a standard domain account. Group Policy application, Windows Update status, endpoint protection, domain resource access, and user-profile creation were verified.

The case demonstrates Windows workstation preparation, Active Directory integration, user-access configuration, and baseline readiness checks relevant to L1 IT Support.
