
# Case 01 — Windows Workstation Setup & Provisioning

## Simulated Service Request

A new employee, **Carla Humble** (Operations), needs a Windows 11 workstation prepared for her first day. The assigned workstation, **ONBOARD01**, must be joined to the `techcorp.local` domain, allow Carla to sign in with a standard user account, and pass basic workstation-readiness checks.

**Business need:** Provide a working domain-connected workstation so the employee can begin using authorized company resources.

> **Lab context:** This is a simulated onboarding request completed in a controlled VirtualBox environment, not a real company deployment. No ServiceNow request was submitted or approved for this case.

## Environment

| Component | Details |
|---|---|
| Workstation | ONBOARD01 — Windows 11 Pro (VirtualBox VM) |
| Domain controller | DC1 — Windows Server 2022 |
| Active Directory domain | `techcorp.local` |
| Domain DNS server | `192.168.56.106` (DC1) |
| Employee account | `TECHCORP\carla.humble` |
| Employee access | Standard domain user |

## Request Triage and Authorization

For a production onboarding request, L1 would confirm the employee, department, requested device, start date, and business requirements with the authorized requester. Account creation, domain joining, and credential handoff would follow the organization's approval and delegated-access procedures.

For this lab, the employee and department were fictionalized, and the provisioning tasks were performed using authorized lab administrator access. No production approval, identity verification, or handoff is claimed.

## Provisioning and Verification

### 1. Configure and join the workstation

Installed Windows 11 Pro, named the workstation `ONBOARD01`, and configured connectivity to DC1. Verified Active Directory DNS discovery before joining `techcorp.local`. After restarting, confirmed domain membership in Windows System Properties and the `ONBOARD01` computer account in Active Directory.

![ONBOARD01 domain membership verified](01-Domain-Join-Verified.png)

### 2. Create the employee account and verify sign-in

Checked Active Directory for an existing Carla Humble account before creating `carla.humble` in the default **Users** container. Required a password change at first sign-in, then signed in to ONBOARD01 using the domain account.

Verified the signed-in identity and workstation with `whoami` and `hostname`. Checked local Administrators membership and Carla's domain group membership: the account belongs to **Domain Users** and was not granted local administrator access.

![Carla's domain sign-in and workstation identity verified](02-Domain-User-Sign-In-Verified.png)

### 3. Verify Group Policy

Used `gpresult` to check policy application:

- **User scope:** `Company Security Policy`
- **Computer scope:** `Default Domain Policy`

These results confirm the GPOs were listed as applied; they do not independently validate every setting within those policies.

![Applied user Group Policy verified](03-Group-Policy-Verified.png)

### 4. Check updates and device status

Windows Update reported **You're up to date**. Device Manager showed no warning symbols or unknown devices. The VirtualBox display-adapter limitation was noted separately and was not treated as a production hardware validation.

![Windows Update status verified](04-Windows-Update-Verified.png)

### 5. Verify endpoint protection

Checked Microsoft Defender Antivirus with PowerShell:

```powershell
Get-MpComputerStatus | Select-Object AMRunningMode, AntivirusEnabled, RealTimeProtectionEnabled
```

Results: **Normal**, **True**, and **True**, respectively. This verifies the reported antivirus and real-time protection state, not the full security posture of a production endpoint.

![Microsoft Defender endpoint protection verified](05-Endpoint-Security-Verified.png)

### 6. Confirm access to domain resources

Signed in as Carla and opened `\\techcorp.local\SYSVOL`. Initial access failed while DC1 was powered off; access succeeded after DC1 was started. No DNS, SMB, or firewall changes were required. Also confirmed Carla's Windows profile folder was created under `C:\Users`.

## Outcome

**Baseline lab provisioning completed.** ONBOARD01 was domain joined, Carla successfully signed in as a standard domain user, and the selected Group Policy, update, antivirus, domain-resource, and user-profile checks passed.

**Scope boundary:** This lab did not include physical laptop deployment, Microsoft 365 licensing, email provisioning, device enrollment, or an actual employee handoff. Those tasks would require separate verification and authorization in a production onboarding workflow.
