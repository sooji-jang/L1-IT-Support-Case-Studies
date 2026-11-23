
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
    A["User cannot sign in to CLIENT1<br/>Your account is configured to<br/>prevent you from using this PC"]

    B["Initial triage:<br/>Which account and workstation?<br/>Can you sign in elsewhere?<br/>When did this start?<br/>What is the business impact?"]

    C["Reproduce sign-in error<br/>on CLIENT1"]

    D["Check user account in ADUC:<br/>Account status and Log On To settings"]

    E{"Account enabled<br/>and unlocked?"}

    F["No → Follow approved account<br/>recovery process or escalate"]

    G{"CLIENT1 allowed<br/>under Log On To?"}

    H["Yes → Investigate other<br/>sign-in restrictions or escalate"]

    I["No → Root cause identified:<br/>Only CLIENT2 is permitted"]

    J{"Workstation access<br/>change authorized?"}

    K["No → Escalate with error,<br/>account status and restriction findings"]

    L["Yes → Add CLIENT1 to allowed<br/>workstations; retain CLIENT2"]

    M["Retry sign-in on CLIENT1<br/>Verify identity using whoami"]

    N{"Sign-in successful?"}

    O["No → Investigate or escalate<br/>with updated findings"]

    P["Yes → Confirm access restored<br/>Document resolution and verification"]

    A --> B --> C --> D --> E
    E -->|No| F
    E -->|Yes| G
    G -->|Yes| H
    G -->|No| I --> J
    J -->|No| K
    J -->|Yes| L --> M --> N
    N -->|No| O
    N -->|Yes| P
```

**Troubleshooting note:** Initial triage questions and alternative branches represent realistic L1 decision-making, not additional actions performed. In the controlled lab, the account was enabled and unlocked, but its AD `Log On To` restriction allowed CLIENT2 only. After correcting the restriction to permit CLIENT1 while retaining CLIENT2, domain sign-in succeeded and `whoami` confirmed `techcorp\abel.tuter`. In production, identity verification and appropriate authorization are required before account changes.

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

**Incident:** `INC0010014`  
**Platform:** ServiceNow Personal Developer Instance  
**Record type:** Incident  
**Status:** Resolved

The incident was documented retrospectively in ServiceNow to demonstrate realistic L1 ticket handling, including internal work notes, customer-visible communication, and resolution details.

### 1. Incident Record

The incident records the Windows sign-in failure affecting `TECHCORP\abel.tuter` on CLIENT1.

![ServiceNow Incident INC0010014](01-ServiceNow-Incident.png)

### 2. Technician Work Notes & Customer Communication

**Internal Work notes**

The technician's notes document the troubleshooting in chronological order:

1. Reproduced the Windows sign-in restriction error on CLIENT1.
2. Confirmed the AD account was enabled and not locked.
3. Identified that the `Log On To` restriction permitted CLIENT2 only.
4. Added CLIENT1 to the permitted workstation list while retaining CLIENT2.
5. Verified successful domain sign-in using `whoami`.

**Customer-visible update**

A concise update was documented explaining that the sign-in restriction had been corrected and that access to CLIENT1 was successfully tested.

The customer communication was simulated for this lab. No actual employee confirmation or production authorization was claimed.

![ServiceNow Work Notes and Customer Comments](05-ServiceNow-WorkNotes-And-Comments.png)

### 3. Incident Resolution

**Root cause:** CLIENT1 was excluded from the user's permitted workstations in Active Directory.

**Corrective action:** Added CLIENT1 to the allowed workstation list while retaining CLIENT2.

**Verification:** Successfully signed in to CLIENT1 using `TECHCORP\abel.tuter` and confirmed the domain account with `whoami`.

The incident was marked **Resolved** following successful technical verification in the controlled lab.

![ServiceNow Incident Resolution](06-ServiceNow-Resolution.png)
