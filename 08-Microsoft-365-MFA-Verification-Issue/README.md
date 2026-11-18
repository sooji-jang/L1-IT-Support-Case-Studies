
# Case 08 — Microsoft 365 MFA Verification Issue

**Environment:** Microsoft 365 Business Premium · Microsoft Entra ID · Conditional Access · Microsoft Authenticator · Outlook on the web  
**Lab user:** David Brown (fictional employee)  
**Outcome:** Resolved in the lab · ServiceNow documentation pending

## Incident Summary

David reported that he could enter his Microsoft 365 password but could not complete MFA verification when signing in to Outlook after replacing his phone. His Microsoft Authenticator was still registered to the previous device, which he could no longer access.

In the lab, the unavailable-phone condition was simulated by leaving the existing Authenticator registration in place and not approving its verification requests.

## Initial Triage & Basic Checks

| Question or check | Finding |
|---|---|
| Which service is affected? | Outlook on the web / Microsoft 365 sign-in. |
| Can the user enter the correct password? | Yes — sign-in progressed to additional verification. |
| What verification methods appear? | Authenticator approval or verification code. |
| Is Microsoft Authenticator registered? | Yes — a usable Authenticator method was registered. |
| Is an independent fallback method available? | No independent method was confirmed. Both offered options could depend on the registered Authenticator. |
| Scope of impact | One simulated user; no wider service issue established. |

The lab required an enforced Conditional Access MFA policy to reproduce the verification prompt. This was environment preparation rather than troubleshooting or resolving David's reported issue.

![Microsoft 365 MFA verification options](02-MFA-Verification-Issue.png)

## Troubleshooting Flow

```mermaid
flowchart TD
    A["User cannot complete Microsoft 365 MFA"] --> B["Confirm reported symptoms and verification options"]
    B --> C{"Accessible alternative method available?"}
    C -->|Yes| D["Guide user through approved verification method"]
    C -->|No| E["Verify user identity using approved procedure"]
    E --> F{"Authorized to perform MFA recovery?"}
    F -->|No| G["Escalate to authorized identity administrator"]
    F -->|Yes| H["Issue Temporary Access Pass"]
    H --> I["User signs in with TAP"]
    I --> J["Register replacement Microsoft Authenticator"]
    J --> K["Test normal Outlook sign-in with MFA"]
    K --> L["Remove temporary recovery credential"]
    L --> M["Document and resolve incident"]
```

*The lab followed the unavailable verification method → simulated identity-verification procedure → administrator-issued TAP → Authenticator re-registration → successful MFA sign-in path. The escalation branch was not tested.*

## Identity Verification Before MFA Recovery

MFA recovery is security-sensitive because unauthorized changes to authentication methods can compromise a user's account.

Before issuing a Temporary Access Pass or resetting MFA methods, an L1 technician should:

1. **Confirm the user's identity details**
   - Obtain the user's full name and work account.
   - Confirm which account requires recovery.

2. **Verify employee information**
   - Cross-check department and employee details against trusted, authorized internal records.
   - Do not rely solely on information supplied by the caller.

3. **Complete independent identity verification**
   - Call back using a trusted telephone number already on file, or
   - Complete manager-assisted verification according to the organization's approved procedures.

4. **Confirm authorization**
   - Proceed only when identity verification is successful and the technician has appropriate authorization.
   - Escalate to the identity or security team when the necessary permissions or verification cannot be obtained.

Technicians should never request or record the user's password, MFA codes, or temporary recovery credentials in support tickets.

**Lab limitation:** David is a fictional employee. These identity-verification procedures were documented as a simulated Service Desk workflow. No actual callback, manager approval, or real-world identity verification was performed.

## Investigation & Findings

The Microsoft Entra account had a registered and usable Microsoft Authenticator method associated with the Pixel 10.

During the controlled simulation, David's password was accepted, but the enforced MFA requirement prevented sign-in without additional verification.

The verification screen offered:

- Approve a request on my Microsoft Authenticator app.
- Use a verification code.

Neither option was confirmed to provide an independent recovery method without access to the registered Authenticator.

**Finding:** The issue was loss of access to the registered authentication device, not an incorrect password or a Microsoft 365 service failure.

A password reset was not required.

## Recovery & Verification

### 1. Temporary Access Pass issued

Using the Microsoft Entra admin center, a one-time Temporary Access Pass was generated for David's lab account.

The pass was configured with a limited activation duration and intended to provide temporary access for authentication-method recovery.

In a production environment, this action would require successful identity verification and appropriate authorization.

![Temporary Access Pass sign-in screen](03-Temporary-Access-Pass-Sign-In.png)

### 2. Account access restored using TAP

David's account was accessed using the Temporary Access Pass without approving an Authenticator request.

The Microsoft My Account portal displayed the welcome page for David Brown.

![Successful Microsoft account access using TAP](04-TAP-Sign-In-Success.png)

This confirmed that temporary recovery authentication provided access to the account. The welcome screen alone does not identify which authentication method was used.

### 3. Microsoft Authenticator re-registered

The previous lab Authenticator registration was removed after preparing a fresh recovery method.

A new one-time TAP was used to access Security info and register Microsoft Authenticator again.

The same physical Pixel 10 was reused as the simulated replacement device.

Microsoft displayed **"Authenticator added"** after registration.

![Microsoft Authenticator registration successful](05-Authenticator-Registered.png)

### 4. Normal MFA sign-in verified

A fresh Outlook sign-in was performed using David's regular account password.

Microsoft requested Authenticator verification, and the number-matching request was approved using the re-registered method.

David successfully accessed Outlook without relying on TAP.

The corresponding Microsoft Entra sign-in record was reviewed for successful MFA authentication.

![Successful MFA sign-in verification](06-MFA-Sign-In-Verified.png)

### 5. Temporary recovery credential removed

After confirming that Microsoft Authenticator worked, the Temporary Access Pass was deleted from David's authentication methods.

No further password reset or authentication-policy changes were required to resolve the simulated incident.

## Resolution

**Resolved in the lab.**

David's simulated MFA access issue was resolved through Temporary Access Pass recovery and Microsoft Authenticator re-registration.

A subsequent Outlook sign-in succeeded using his regular password and registered MFA method. The temporary recovery credential was removed.

**L1 scope:** An L1 technician can confirm the reported symptoms, review permitted authentication-method information, follow identity-verification procedures, guide the user through Authenticator registration, verify access, and document the outcome.

Creating a TAP or changing authentication methods requires appropriate delegated permissions. If the technician lacks authorization, the recovery should be escalated.

In a real workplace, the employee would sign in to their own account and register the replacement phone, with guidance from the technician. The lab simulated both roles.

## ServiceNow Documentation

**Pending — ServiceNow Personal Developer Instance unavailable.**

The technical lab was completed before the ServiceNow incident could be created.

Once the instance becomes available, the incident will be documented through the normal assignment workflow, including:

- Initial user report and incident classification.
- Simulated identity-verification procedure.
- Technical investigation and observed findings.
- Authorized recovery actions.
- Customer-visible communication.
- Final verification and resolution.

The ticket will accurately identify the retrospective lab documentation and will not claim that a real-world identity verification or ServiceNow workflow was completed during the technical exercise.

<!-- Planned ServiceNow screenshots:
01-ServiceNow-Incident.png
07-ServiceNow-Resolution.png
-->
