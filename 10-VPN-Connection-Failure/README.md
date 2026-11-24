
# Case 10 — VPN Connection Failure

**ServiceNow incident:** `INC0010031` · **Status:** Resolved  
**Environment:** Windows 11 (CLIENT1) · Tailscale VPN · Windows 11 (Novo-26) · ServiceNow  
**Lab user:** Abel Tuter (`TECHCORP\abel.tuter`)  
**Outcome:** VPN connectivity restored; communication with the remote device verified

## Incident Summary

An employee reported being unable to connect to the VPN from CLIENT1, preventing access to a remote device needed for work.

The issue was reproduced using Tailscale, a mesh VPN connecting CLIENT1 and Novo-26. The objective was to determine whether the failure involved general network connectivity or the VPN client, restore the connection, and verify communication with the remote device.

![ServiceNow incident opened for the reported VPN connection failure](01-ServiceNow-Incident.png)

## Initial Triage & First-Contact Assessment

| Question / Check | Lab Finding |
|---|---|
| What is the reported problem? | The employee cannot connect to the VPN. |
| Which workstation is affected? | CLIENT1 — Windows 11. |
| What is the business impact? | Unable to communicate with a remote device needed for work. |
| Which VPN is being used? | Tailscale, connecting CLIENT1 to Novo-26. |
| Was the connection previously working? | Yes. Tailscale connectivity was verified before reproducing the failure. |
| Is general network connectivity available? | External TCP connectivity succeeded during troubleshooting. |
| Are other users affected? | Not established; testing was limited to CLIENT1. |

In production, L1 would confirm the exact error, when the issue started, whether other users were affected, and whether the employee could access the internet without the VPN. The investigation would then focus on the VPN client, authentication, or connection path based on the findings.

## Investigation & Findings

### 1. Reproduce the VPN Connection Failure

Tailscale was configured on CLIENT1 and Novo-26, and successful connectivity was established in both directions before introducing the controlled fault.

After disconnecting Tailscale on CLIENT1, attempted to reach the remote device using:

```powershell
tailscale ping novo-26
```

**Observed:** `Tailscale is stopped`

![VPN connection failure observed on CLIENT1](02-VPN-Connection-Failure.png)

**Finding:** The Tailscale client was stopped, preventing the connectivity test from reaching Novo-26. The result identified the VPN connection state but did not establish whether CLIENT1 had a broader network problem.

### 2. Verify External Network Connectivity

Tested external TCP connectivity from CLIENT1 while Tailscale remained disconnected:

```powershell
Test-NetConnection 1.1.1.1 -Port 443
```

**Observed:** `TcpTestSucceeded : True`

![External TCP connectivity successful while Tailscale was stopped](03-Network-Connectivity-Verified.png)

**Finding:** CLIENT1 could establish an external TCP connection to the tested destination despite the VPN being disconnected.

This supported a VPN-specific connectivity issue rather than a complete loss of network access. The test did not verify every external service or network protocol.

## Resolution & Verification

### 1. Restore the VPN Connection

Reconnected Tailscale on CLIENT1 using:

```powershell
tailscale up
```

The command completed without errors.

No DNS, network adapter, or firewall configuration changes were required.

### 2. Retest VPN Connectivity

Repeated the original connectivity test:

```powershell
tailscale ping novo-26
```

**Observed:** A successful `pong from novo-26` response.

![Tailscale connectivity to Novo-26 successfully restored](04-VPN-Connection-Restored.png)

**Verification:** CLIENT1 successfully communicated with Novo-26 through Tailscale after reconnection. The same test that failed while Tailscale was stopped now succeeded.

This verified VPN connectivity between the two devices. Access to a specific corporate application, shared folder, or traditional VPN gateway was outside the scope of this lab.

## L1 Authorization & Escalation

Checking basic network connectivity, reviewing VPN client status, and reconnecting an authorized VPN client are common L1 troubleshooting activities.

In production, L1 would follow the organization's approved VPN configuration and authentication procedures. Repeated connection failures, MFA or certificate issues, VPN server outages, policy restrictions, or suspected security problems may require escalation to the appropriate network or security team.

The simulated failure was resolved by reconnecting the stopped VPN client. No VPN infrastructure changes or escalation were required.

## ServiceNow Documentation

The incident was documented in ServiceNow as `INC0010031`, including three chronological internal work notes:

1. **Initial investigation:** Reproduced the VPN failure on CLIENT1 and recorded the "Tailscale is stopped" message.
2. **Network connectivity assessment:** Confirmed external TCP connectivity using `Test-NetConnection 1.1.1.1 -Port 443`, narrowing the investigation to the VPN connection.
3. **Resolution and verification:** Reconnected Tailscale and confirmed successful communication with Novo-26.

A customer-visible update explained that the VPN connection had been restored and communication with the remote device was successfully tested.

![ServiceNow work notes and customer-visible update](05-ServiceNow-Work-Notes-and-Comments.png)

The incident was marked **Resolved**, with resolution notes documenting the corrective action and successful connectivity test.

![Resolved ServiceNow incident with resolution information](06-ServiceNow-Resolution.png)

## Outcome

**Resolved and verified.** Tailscale was stopped on CLIENT1, preventing VPN communication with Novo-26 while external TCP connectivity remained available.

After reconnecting Tailscale, the original connectivity test returned a successful response, confirming that VPN communication between the two devices was restored.
