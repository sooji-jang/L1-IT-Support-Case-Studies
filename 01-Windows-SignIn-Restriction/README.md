
# Case 01 — Windows Sign-in Denied by AD Workstation Restriction

## Incident Summary

A user was unable to sign in to a domain-joined Windows 11 workstation (CLIENT1) using their work account.

Windows displayed the following error:

> Your account is configured to prevent you from using this PC.

**Environment**
- Windows Server 2022 — Active Directory Domain Services
- Windows 11 — Domain-joined workstation (CLIENT1)
- Domain: `techcorp.local`
- Affected account: `TECHCORP\abel.tuter`

## Initial Triage & Basic Checks

The sign-in error suggested an account or workstation restriction. Basic account checks were completed before investigating the restriction.

| Check | Finding |
|---|---|
| Affected workstation | CLIENT1 |
| Reported error | Account configured to prevent use of this PC |
| AD account status | Enabled |
| Account lockout | Not locked |

The account was enabled and not locked. Based on the error and initial findings, the investigation proceeded to the account's workstation sign-in restrictions.

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User unable to sign in to CLIENT1"]
    B["Confirm exact Windows error"]
    C["Check AD account status"]
    D{"Account enabled and not locked?"}
    E["Investigate account state"]
    F["Review AD Log On To settings"]
    G{"CLIENT1 permitted?"}
    H["Investigate other sign-in causes"]
    I["CLIENT2 listed; CLIENT1 missing"]
    J["Add CLIENT1 to permitted workstations"]
    K["Retest domain sign-in"]
    L["Sign-in successful"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F --> G
    G -->|Yes| H
    G -->|No| I --> J --> K --> L
```

## Investigation & Findings

### 1. Windows Sign-in Failure

Attempted to sign in to CLIENT1 using `TECHCORP\abel.tuter`.

Windows denied sign-in with a workstation restriction message.

![Windows Sign-in Error](02-Windows-SignIn-Error.png)

### 2. Active Directory Workstation Restriction

Opened Active Directory Users and Computers (`dsa.msc`) and reviewed:

**User Properties → Account → Log On To**

The account was configured to permit sign-in to CLIENT2 only. CLIENT1 was not included in the permitted workstation list.

This explained the sign-in restriction on CLIENT1.

![AD Workstation Restriction](03-AD-Workstation-Restriction.png)

## Resolution & Verification

In a production environment, the workstation restriction would be verified with the appropriate account owner before making changes.

For this lab, CLIENT1 was added to the permitted workstation list while retaining CLIENT2.

After the change, successfully signed in to CLIENT1 using `TECHCORP\abel.tuter`.

Ran `whoami` to confirm the signed-in domain account.

![Successful Domain Sign-in](04-Successful-Domain-SignIn.png)

**Result:** Sign-in to CLIENT1 was successful. The workstation restriction error no longer appeared.

## ServiceNow Documentation

*Pending — ServiceNow developer instance unavailable.*

The opening incident, technician work notes, customer-visible update, and resolution record will be added when the instance is available.
