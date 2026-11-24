
# Case 04 — Microsoft 365 MFA Verification Issue

**Category:** Microsoft 365 / Identity & Authentication  
**Ticket Type:** Incident (Simulated)  
**Environment:** Microsoft 365 Business Premium | Microsoft Entra ID | Conditional Access | Microsoft Authenticator | Outlook on the web  
**Affected User:** David Brown — Fictional Employee  
**Microsoft 365 Account:** `david.brown@techcorp993.onmicrosoft.com`  
**ServiceNow Incident:** `INC0010021`  
**Status:** Resolved — Technical verification and ServiceNow documentation completed

---

## 1. Incident Summary

**Simulated user report:**

> "I replaced my phone, and now I can't complete Microsoft 365 verification. My password works, but I can't approve the Microsoft Authenticator request to access Outlook."

David Brown reported being unable to complete multi-factor authentication (MFA) when signing in to Outlook on the web after replacing his phone.

Although his account password was accepted, he could not complete the additional verification required to access Microsoft 365.

**Business impact:** The user could not access Outlook. The exact urgency and operational impact would need to be established during initial triage.

**Controlled lab reproduction:** An existing Microsoft Authenticator registration was retained while access to its verification requests was treated as unavailable. The sign-in attempt could therefore progress past password entry but not complete the required MFA challenge.

This was a simulated device-access issue. The same physical Pixel 10 was later reused during recovery to represent the replacement phone.

The fault preparation and Conditional Access configuration were separate from the incident investigation.

The technical recovery and verification were subsequently documented in ServiceNow incident `INC0010021`.

---

## 2. Initial Triage & Basic Checks

The initial assessment focused on determining whether the problem involved account credentials, an unavailable verification method, or a broader Microsoft 365 sign-in issue.

| Question or Check | Finding |
|---|---|
| Which service is affected? | Outlook on the web / Microsoft 365 sign-in |
| Can the user enter the correct password? | Yes — sign-in progressed to additional verification |
| What verification options appear? | Authenticator approval or verification code |
| Is Microsoft Authenticator registered? | Yes — an Authenticator method was registered |
| Is an independent fallback available? | No independent accessible method was confirmed |
| Scope of impact | One simulated user; no wider service issue established |
| Business impact | Outlook access blocked; exact operational urgency not established |

The available verification options did not establish that David had an independent recovery method. Both options could rely on the existing Authenticator registration.

An enforced Conditional Access MFA policy was required to reproduce the verification prompt. This was lab preparation rather than an action taken to resolve David's reported problem.

![Microsoft 365 MFA verification options](02-MFA-Verification-Issue.png)

**Initial finding:** The account progressed beyond password authentication but could not complete the required MFA challenge.

This directed the investigation toward the registered authentication methods rather than immediately resetting the user's password.

**What this screenshot proves:** Microsoft 365 required additional verification through the available Authenticator options.

**What this screenshot does not prove:** That the registered phone was permanently unavailable or that an independent recovery method existed.

### L1 Intake Considerations

During a real support interaction, the technician should also establish:

- Whether the user recently replaced, lost, or reset their phone.
- Whether they can access another registered verification method.
- Whether the problem affects one service or multiple Microsoft 365 applications.
- Whether other employees are experiencing similar issues.
- How the loss of access affects the user's work.

These questions represent realistic L1 triage, not a recorded conversation with an actual employee.

---

## 3. Troubleshooting Flow

```mermaid
flowchart TD
    A["User cannot complete<br/>Microsoft 365 MFA"]

    B["Confirm symptoms, affected service,<br/>password acceptance and<br/>available verification options"]

    C{"Accessible alternative<br/>verification method available?"}

    D["Yes → Guide user through<br/>approved verification method"]

    E["No → Complete approved<br/>identity-verification procedure"]

    F{"Identity verified and<br/>recovery authorized?"}

    G["No → Escalate to authorized<br/>identity or security team"]

    H["Yes → Authorized administrator<br/>issues Temporary Access Pass"]

    I["User signs in using TAP"]

    J["Remove inaccessible registration<br/>and register replacement Authenticator"]

    K["Test fresh Outlook sign-in<br/>using regular password and MFA"]

    L{"Normal MFA<br/>sign-in successful?"}

    M["No → Continue investigation<br/>or escalate with findings"]

    N["Yes → Remove temporary<br/>recovery credential"]

    O["Document verification,<br/>communicate outcome<br/>and resolve incident"]

    A --> B --> C
    C -->|Yes| D --> K
    C -->|No| E --> F
    F -->|No| G
    F -->|Yes| H --> I --> J --> K
    K --> L
    L -->|No| M
    L -->|Yes| N --> O
```

**Troubleshooting note:** Alternative branches illustrate realistic L1 decision-making and do not imply that every branch was tested.

The controlled lab followed the unavailable verification method → simulated identity-verification procedure → administrator-issued Temporary Access Pass → Authenticator re-registration → successful normal MFA sign-in path.

No real organizational identity verification, manager approval, or production authorization was performed. The escalation branch was not tested.

---

## 4. Identity Verification Before MFA Recovery

MFA recovery is security-sensitive because unauthorized authentication-method changes could compromise an employee's account.

Before issuing a Temporary Access Pass or changing authentication methods, a technician must follow the organization's established identity-verification and authorization procedures.

### 1. Confirm the Affected Account

- Obtain the user's full name and work account.
- Identify the account requiring recovery.
- Confirm the reported authentication issue.

### 2. Review Trusted Employee Records

- Cross-check the user's department and employee information against authorized internal records.
- Do not rely solely on information supplied during the support interaction.

### 3. Complete Independent Identity Verification

Depending on organizational policy:

- Contact the employee through a trusted telephone number already on file.
- Use an approved manager-assisted verification process.
- Follow the organization's established identity-recovery procedure.

### 4. Confirm Authorization

- Verify that the technician has the required delegated permissions.
- Confirm that recovery is authorized before changing authentication methods.
- Escalate to the identity or security team when verification or authorization cannot be established.

**Security requirement:** Never request or record passwords, MFA codes, or Temporary Access Pass values in ServiceNow tickets, screenshots, or support documentation.

**Lab limitation:** David Brown is a fictional employee. The identity-verification procedures were documented as part of the simulated Service Desk workflow. No actual employee callback, independent identity verification, or manager approval was performed.

---

## 5. Investigation & Findings

### 5.1 Confirm the Registered Authentication Method

The Microsoft Entra account had a registered Microsoft Authenticator method associated with the Pixel 10 used in the lab.

During the controlled simulation:

- David's regular password was accepted.
- Conditional Access required additional verification.
- Microsoft Authenticator approval and verification-code options were presented.
- The existing Authenticator requests were not approved.
- No independent accessible fallback method was confirmed.

**Finding:** The simulated loss of access to the registered authentication method prevented completion of MFA.

This was not an incorrect-password issue, and no evidence established a Microsoft 365 service outage.

**L1 decision:** A password reset would not address the unavailable Authenticator method. The appropriate next step was authorized authentication-method recovery.

---

## 6. Recovery & Verification

The recovery was performed using lab administrator permissions.

In a production environment, the technician would first complete identity verification and obtain any required authorization. TAP issuance and authentication-method administration must be performed by personnel with appropriate delegated permissions.

### 6.1 Temporary Access Pass Issued

Using the Microsoft Entra admin center, a one-time Temporary Access Pass (TAP) was generated for David's lab account.

The pass was configured with a limited validity period and used to support temporary account access during authentication-method recovery.

No TAP value is included in this documentation.

![Temporary Access Pass sign-in screen](03-Temporary-Access-Pass-Sign-In.png)

**What this screenshot proves:** The Microsoft sign-in process provided a Temporary Access Pass authentication option during the recovery procedure.

**What it does not prove:** That normal Authenticator verification had been restored.

### 6.2 Account Access Restored Using TAP

David's account was accessed using the Temporary Access Pass without approving the existing Authenticator request.

The Microsoft My Account portal displayed the welcome page for David Brown.

![Successful Microsoft account access using TAP](04-TAP-Sign-In-Success.png)

**Finding:** Temporary recovery authentication successfully provided access to the account.

The welcome screen confirms account access but does not, by itself, identify which authentication method was used.

**Next action:** Restore a usable Microsoft Authenticator registration and verify normal MFA sign-in.

### 6.3 Microsoft Authenticator Re-Registered

During recovery:

1. Prepared temporary recovery access for the account.
2. Removed the previous lab Microsoft Authenticator registration.
3. Issued a new one-time TAP.
4. Accessed the account's Security info settings.
5. Registered Microsoft Authenticator again.
6. Confirmed Microsoft's **"Authenticator added"** message.

The same physical Pixel 10 was reused to simulate the replacement device.

![Microsoft Authenticator registration successful](05-Authenticator-Registered.png)

**Finding:** A new Microsoft Authenticator registration was successfully added.

**What this screenshot proves:** Registration completed successfully.

**What it does not prove:** That a subsequent Outlook sign-in would succeed using the newly registered method.

A fresh sign-in was required to verify the recovery.

### 6.4 Normal MFA Sign-In Verified

Performed a new Outlook sign-in using David's regular Microsoft 365 account password.

Microsoft requested Authenticator verification, and the number-matching request was approved using the re-registered method.

David successfully accessed Outlook without using a Temporary Access Pass.

The corresponding Microsoft Entra sign-in record was reviewed and confirmed successful MFA authentication.

![Successful MFA sign-in verification](06-MFA-Sign-In-Verified.png)

**Verification results:**

| Verification | Result |
|---|---|
| Regular account password | Accepted |
| Re-registered Microsoft Authenticator | Verification successful |
| Number-matching challenge | Approved |
| Outlook access | Successful |
| Microsoft Entra sign-in record | Successful MFA authentication |
| Temporary Access Pass required for normal sign-in | No |

**Outcome:** Normal Microsoft 365 MFA functionality was restored in the controlled lab.

### 6.5 Temporary Recovery Credential Removed

After successful verification, the Temporary Access Pass was deleted from David's authentication methods.

No further password reset or authentication-policy change was required.

Removing the temporary recovery credential completed the lab recovery process.

---

## 7. Resolution & L1 Scope

**Resolved in the controlled lab.**

David's simulated MFA issue was resolved through Temporary Access Pass recovery and Microsoft Authenticator re-registration.

A subsequent Outlook sign-in succeeded using his regular password and the re-registered verification method. The temporary recovery credential was removed.

### L1 Responsibilities

An L1 technician may be responsible for:

- Confirming the reported sign-in symptoms and affected services.
- Checking permitted information about registered authentication methods.
- Following the organization's independent identity-verification procedure.
- Determining whether an accessible alternative verification method exists.
- Guiding the user through approved Authenticator registration.
- Verifying successful account access.
- Documenting actions, findings, and the outcome.

### Authorization & Escalation

Issuing a Temporary Access Pass or removing authentication methods requires appropriate delegated permissions and authorization.

Escalation is required when:

- Identity verification cannot be completed.
- The technician lacks the necessary administrative permissions.
- The recovery request appears suspicious or inconsistent with established records.
- Temporary recovery authentication fails.
- MFA continues to fail after registration.

A useful escalation should include the affected account, business impact, available methods, relevant error information, completed checks, and the outstanding problem.

**Production distinction:** In a workplace, the employee would normally sign in to their own account and register their replacement phone with guidance from authorized support personnel. The lab simulated both the employee and administrator roles.

No real employee confirmation or escalation occurred.

---

## 8. ServiceNow Documentation

**Incident:** `INC0010021`  
**Caller:** David Brown  
**Category:** Software  
**Subcategory:** Service  
**Affected service:** Microsoft 365 / Outlook on the web  
**Affected account:** `david.brown@techcorp993.onmicrosoft.com`  
**Assigned technician:** ITIL User  
**Final state:** Resolved  
**Platform:** ServiceNow Personal Developer Instance

The completed technical investigation was documented retrospectively in ServiceNow to demonstrate realistic incident ownership, identity-recovery documentation, customer-visible communication, and resolution verification.

The ServiceNow record distinguishes the simulated identity-verification process from the technical recovery actually performed using lab administrator permissions.

### 8.1 Incident Creation & Assignment

Created an incident for David Brown's inability to complete Microsoft 365 MFA after replacing his phone.

**Short description:**

`Unable to complete Microsoft 365 MFA after phone replacement`

**Initial incident description:**

> User reports being unable to complete multi-factor authentication (MFA) when signing in to Outlook on the web after replacing their phone.
>
> Affected user: David Brown  
> Microsoft 365 account: david.brown@techcorp993.onmicrosoft.com  
> Affected service: Microsoft 365 / Outlook on the web
>
> User can enter their password but cannot complete the additional verification required to access the account.
>
> The user reports that Microsoft Authenticator was associated with the previous phone, which is no longer accessible.
>
> Business impact: Unable to access Outlook. Exact urgency and operational impact require confirmation.
>
> Initial investigation is required to review available authentication methods and determine the appropriate recovery procedure. Identity verification and authorization are required before any MFA recovery action.

The incident was assigned to **ITIL User** and moved to **In Progress**.

The opening description focused on the reported symptoms, affected service, and security considerations rather than presenting the recovery method as a predetermined solution.

![ServiceNow Incident In Progress](01-ServiceNow-Incident.png)

### 8.2 Technician Work Notes & Customer Communication

The investigation and recovery actions were documented in chronological internal Work notes.

**Internal Work notes — INC0010021**

1. Reviewed the reported Microsoft 365 sign-in issue for David Brown (`david.brown@techcorp993.onmicrosoft.com`). User reported being unable to complete MFA after replacing their phone.

2. Confirmed the account password was accepted, but Outlook sign-in required additional verification through Microsoft Authenticator. Available options were app approval or verification code; no independent accessible fallback method was confirmed.

3. Reviewed the registered authentication method in Microsoft Entra ID. Microsoft Authenticator was associated with the Pixel 10 used in the controlled lab.

4. Documented the required identity-verification and authorization procedures. These were simulated for the lab; no real employee callback, independent identity verification, or manager approval was performed.

5. Using lab administrator permissions, issued a one-time Temporary Access Pass (TAP) and verified that David's Microsoft account could be accessed without approving the existing Authenticator request.

6. Removed the previous lab Authenticator registration during recovery. Issued a new one-time TAP and re-registered Microsoft Authenticator using the same physical Pixel 10 as the simulated replacement phone. Microsoft confirmed "Authenticator added."

7. Performed a fresh Outlook sign-in using David's regular password. Approved the number-matching request with the newly registered Authenticator and verified successful Outlook access. Reviewed the corresponding successful MFA sign-in record in Microsoft Entra ID.

8. Deleted the Temporary Access Pass after verifying normal MFA functionality. No password reset or authentication-policy change was required. Recovery and verification were completed in the controlled lab; no real employee confirmation was obtained.

These notes document the actions actually performed while identifying the simulated elements and respecting the security sensitivity of MFA recovery.

No passwords, TAP values, or MFA codes were recorded.

**Customer-visible update — Additional comments**

> Your Microsoft 365 sign-in issue has been resolved. Microsoft Authenticator was registered again, and we successfully verified access to Outlook using your regular password and the updated verification method.
>
> Temporary recovery access has been removed. Please let us know if you experience any further sign-in issues.

The customer-visible communication summarized the completed recovery and verified outcome without disclosing sensitive authentication information.

This was simulated customer communication recorded in ServiceNow. It does not represent an actual conversation or independent confirmation from a real employee.

![ServiceNow Work Notes and Customer Comments](07-ServiceNow-WorkNotes-And-Comments.png)

### 8.3 Incident Resolution

After documenting the recovery and verification, the incident was moved to **Resolved**.

**Resolution summary**

**Root cause:** The user could not complete Microsoft 365 MFA because the registered Microsoft Authenticator method was associated with a phone that was unavailable in the simulated scenario. No independent accessible fallback method was confirmed.

**Resolution:** Using lab administrator permissions, issued a Temporary Access Pass to restore account access. Removed the previous Authenticator registration, issued a new one-time TAP, and registered Microsoft Authenticator again. Identity verification and authorization were simulated; no real organizational approval was obtained.

**Verification:** Completed a fresh Outlook sign-in using David's regular account password and the re-registered Authenticator. Confirmed successful MFA authentication in Microsoft Entra sign-in records. Deleted the temporary recovery credential after verification.

No password reset or authentication-policy change was required.

**L1 authorization boundary:** In production, MFA recovery requires independent identity verification and appropriate delegated authorization. Administrative recovery actions must be performed or approved by authorized personnel.

The incident was resolved based on direct functional verification in the controlled lab. No separate confirmation from a real employee was obtained.

![ServiceNow Incident Resolution](08-ServiceNow-Resolution.png)

---

## 9. Key Takeaways

This case demonstrates why MFA support requires both technical troubleshooting and security judgment.

The account password was accepted, but the unavailable registered authentication method prevented completion of Microsoft 365 sign-in.

Rather than resetting an unrelated password or weakening the MFA policy, the controlled lab used Temporary Access Pass recovery to re-register Microsoft Authenticator and restore normal authentication.

Successful recovery was verified through a fresh Outlook sign-in using the regular password and newly registered Authenticator. Temporary recovery access was removed afterward.

The ServiceNow incident demonstrates how an L1 technician should document an identity-sensitive issue while distinguishing permitted support activities from administrator-authorized changes.

**Skills demonstrated:**

- Microsoft 365 authentication troubleshooting
- Microsoft Entra ID authentication-method investigation
- Microsoft Authenticator registration and recovery
- Temporary Access Pass recovery workflow
- Conditional Access and MFA fundamentals
- Identity-verification and security awareness
- L1 authorization and escalation judgment
- Functional sign-in verification
- Microsoft Entra sign-in log review
- ServiceNow incident management
- Technician Work notes and customer communication
- Accurate resolution documentation

**Guiding principle:**

*Work systematically, investigate purposefully, resolve efficiently, and document accurately.*
