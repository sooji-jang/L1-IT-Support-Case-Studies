
# Case 03 — Active Directory Account Lockout

**ServiceNow incident:** `INC0010025` · **Status:** Resolved  
**Environment:** Windows Server 2022 (DC1) · Active Directory Domain Services · Windows 11 (CLIENT1) · ServiceNow  
**Lab user:** Abel Tuter (`TECHCORP\abel.tuter`)  
**Outcome:** Account unlocked; domain sign-in verified on CLIENT1

## Incident Summary

An employee reports being unable to sign in to their Windows workstation because their domain account is locked. In the controlled lab, CLIENT1 displayed the account-lockout message for Abel Tuter after repeated incorrect domain-password attempts.

The ServiceNow incident was opened before technical investigation. The goal was to verify the account state, review available lockout evidence, restore access within an authorized L1 workflow, and retest the original sign-in task.

![ServiceNow incident opened for Abel's reported sign-in problem](01-ServiceNow-Incident.png)

## Initial Triage & First-Contact Assessment

| Question / check | Lab finding |
|---|---|
| What is the reported problem? | Abel cannot sign in to Windows; CLIENT1 displays an account-lockout message. |
| Which account and device are affected? | `TECHCORP\abel.tuter` on CLIENT1. |
| What is the immediate impact? | Windows desktop access is blocked for this lab account. |
| Is the account disabled or locked? | Checked in AD; account was enabled and locked. |
| When did it start, and does it affect other devices? | Not established through a real employee interview. |
| Has identity been verified through an employer-approved method? | No; this was a self-administered lab account. |

In production, L1 would confirm the exact error, timing, business impact, whether the password was recently changed, and whether the problem recurs on other devices. Identity verification and delegated authority are required **before** unlocking an actual employee's account; those workplace steps were not performed in this lab.

![Windows sign-in screen showing Abel's account is locked](02-Windows-Account-Locked.png)

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User reports Windows sign-in blocked"] --> B["Confirm error, affected account and impact"]
    B --> C{"Account locked in AD?"}
    C -->|No| D["Investigate another sign-in cause"]
    C -->|Yes| E["Review lockout policy and Event 4740"]
    E --> F{"Suspicious or repeated lockout?"}
    F -->|Yes| G["Escalate to identity/security team"]
    F -->|No| H["Verify identity and L1 authorization"]
    H --> I{"Unlock permitted?"}
    I -->|No| J["Route to authorized team"]
    I -->|Yes| K["Unlock account in ADUC"]
    K --> L["Confirm unlocked status and test sign-in"]
    L --> M{"Sign-in successful?"}
    M -->|No| N["Continue diagnosis or escalate"]
    M -->|Yes| O["Document outcome and resolve ticket"]
```

*The hands-on path was lockout shown on CLIENT1 → AD status confirmed → effective policy and Event 4740 reviewed → account unlocked → AD status and Windows sign-in verified. Identity checks, approvals, and alternate branches describe production decisions, not actions claimed as completed in the lab.*

## Investigation & Findings

### 1. Confirm account status in Active Directory

On DC1, checked Abel's account using PowerShell:

```powershell
Get-ADUser -Identity "abel.tuter" -Properties LockedOut,Enabled |
Select-Object SamAccountName,Enabled,LockedOut
```

**Observed:** `Enabled = True` and `LockedOut = True`.

![PowerShell confirming Abel's AD account was enabled and locked](03-AD-Account-Lockout-Confirmed.png)

**Finding:** The sign-in failure was associated with a genuine AD account lockout, not a disabled account. This confirmed the account state independently of the Windows error message.

### 2. Review lockout policy and security event

The effective fine-grained policy for Abel was `Lab-Account-Lockout-Policy`, with a **three-attempt lockout threshold**, **30-minute lockout duration**, and **30-minute observation window**.

On DC1, reviewed **Event Viewer → Windows Logs → Security → Event ID 4740** for `abel.tuter`. The event recorded the account lockout and included a caller-computer field for investigation.

![Security Event 4740 recording the domain account lockout](04-AD-Lockout-Event.png)

**Finding:** The effective policy explains why repeated incorrect password submissions can lock the account, and Event 4740 provides a recorded lockout event. The caller-computer field is useful for investigating a source; it does **not**, by itself, prove why the wrong password was supplied or rule out recurring credential failures.

## Resolution & Verification

### 1. Unlock the account

In **Active Directory Users and Computers (`dsa.msc`) → Abel Tuter → Properties → Account**, selected **Unlock account** and applied the change. No password reset or account-permission change was needed.

Verified the account state again:

```powershell
Get-ADUser -Identity "abel.tuter" -Properties Enabled,LockedOut |
Select-Object SamAccountName,Enabled,LockedOut
```

**Observed:** `Enabled = True` and `LockedOut = False`.

![Active Directory account state after the unlock](05-AD-Account-Unlock-Verified.png)

### 2. Retest the original sign-in task

Signed in to CLIENT1 using Abel's existing domain credentials. The Windows desktop loaded successfully. In Command Prompt, ran:

```cmd
whoami
```

**Observed:** `techcorp\abel.tuter`.

![Successful Windows sign-in verified using whoami](06-Successful-SignIn.png)

**Verification:** The originally blocked workstation sign-in succeeded after the unlock. `whoami` confirms the signed-in command session's account; this test does not establish whether future lockouts might recur.

## L1 Authorization & Escalation

In a workplace, L1 should follow the organization's identity-verification procedure and unlock only if the action is delegated and permitted. An unexpected caller computer, suspected compromise, repeated immediate lockouts, or insufficient permissions warrants investigation or escalation rather than repeated unlocks. In this lab, the test account was administered directly; **no real-user identity check, corporate approval, or escalation was performed**.

A separate domain-connectivity problem encountered during preparation was corrected to make authentication testing possible. It was **not** the root cause documented for this account-lockout incident.

## ServiceNow Documentation

The incident was documented in ServiceNow as `INC0010025`, including chronological internal work notes, a simulated customer-visible restoration update, and a resolution record.

![ServiceNow activity showing technician work notes and customer-visible comment](07-ServiceNow-WorkNotes-And-Comments.png)

![Resolved ServiceNow incident with resolution code and notes](08-ServiceNow-Resolution.png)

The customer-visible comment represents lab ticket communication; it is **not** evidence that an actual employee replied or confirmed the fix. The sign-in verification was performed directly in the lab.

## Resolution

**Resolved and verified in the lab.** Abel's enabled AD account was confirmed locked, with Event ID 4740 recording the lockout. After an ADUC unlock, the account showed `LockedOut = False` and the original Windows sign-in succeeded on CLIENT1.

**L1 takeaway:** Verify the reported symptom and account state, review relevant lockout evidence before changing access, respect identity and authorization boundaries, test the user's original task, and document only observed results.
