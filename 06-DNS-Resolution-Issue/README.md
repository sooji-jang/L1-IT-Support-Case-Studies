
# Case 06 — Website Access Failure Due to DNS Misconfiguration

## Incident Summary

A user was unable to access a website on their Windows 11 workstation. When attempting to open `www.wikipedia.org` in Microsoft Edge, the browser displayed:

> Hmmm... can't reach this page. The server IP address could not be found.

The issue was reproduced in a controlled lab by configuring CLIENT1 with incorrect DNS server addresses, preventing the workstation from resolving website names.

**Environment**
- Windows 11 — Domain-joined workstation (CLIENT1)
- Windows Server 2022 — Active Directory and DNS (DC1)
- Domain: `techcorp.local`
- Internal DNS server: `192.168.56.106`
- VirtualBox networking: Host-only and NAT adapters
- Affected account: `TECHCORP\abel.tuter`
- Affected website: `www.wikipedia.org`

## Initial Triage & Basic Checks

The investigation focused on determining whether CLIENT1 had a general network connectivity problem or a DNS name resolution problem.

| Check | Finding |
|---|---|
| Reported issue | Website could not be reached |
| Browser error | Server IP address could not be found |
| Network adapters | Host-only and NAT adapters present |
| External connectivity by IP | Successful — TCP port 443 |
| Default DNS lookup | Failed — DNS request timed out |
| Direct query to an alternative DNS server | Successful |

Since CLIENT1 could establish an external connection by IP address but could not resolve website names using its configured DNS servers, the investigation focused on DNS configuration.

## Investigation & Findings

### 1. Website Access Failure

On CLIENT1, attempted to open `https://www.wikipedia.org` in Microsoft Edge.

The website failed to load, and the browser reported that the server IP address could not be found.

This established the visible symptom but did not identify the underlying cause.

![Website DNS Error](02-Website-DNS-Error.png)

### 2. Network Connectivity and DNS Configuration

Checked the workstation's network configuration using:

```cmd
ipconfig /all
```

Tested external connectivity by IP address using PowerShell:

```powershell
Test-NetConnection 1.1.1.1 -Port 443
```

**Finding:** `TcpTestSucceeded : True`

This confirmed that CLIENT1 could establish an external TCP connection without requiring DNS name resolution.

Reviewed configured DNS servers using:

```powershell
Get-DnsClientServerAddress
```

**Findings:**
- IPv4 DNS: `192.0.2.53`
- IPv6 DNS: `2001:db8::53`

These were incorrect DNS server addresses deliberately configured for the lab.

Both IPv4 and IPv6 settings were included because the NAT adapter had previously provided a working IPv6 DNS server, allowing name resolution to continue despite the IPv4 misconfiguration.

![DNS Server Configuration](03-DNS-Server-Configuration.png)

### 3. DNS Lookup Comparison

Tested name resolution using the configured DNS server:

```cmd
nslookup www.wikipedia.org
```

**Finding:** The DNS request timed out without returning the website's IP address.

Next, queried an alternative DNS server directly:

```cmd
nslookup www.wikipedia.org 1.1.1.1
```

**Finding:** The query succeeded and returned IPv4 and IPv6 addresses for the website.

This confirmed that DNS resolution worked through an alternative server while CLIENT1's configured DNS servers failed to respond.

The results supported a DNS configuration issue rather than a complete loss of network connectivity.

![DNS Lookup Comparison](04-DNS-Lookup-Comparison.png)

## Resolution & Verification

In a production environment, DNS settings would be checked against the organization's approved network configuration before making changes.

For this controlled lab, CLIENT1's original DNS settings were restored.

### Corrective Action

**Ethernet — Host-only adapter**
- Restored preferred IPv4 DNS server to `192.168.56.106` (DC1).
- Left the alternate DNS server blank.

**Ethernet 2 — NAT adapter**
- Restored IPv4 DNS to **Obtain DNS server address automatically**.
- Restored IPv6 DNS to **Obtain DNS server address automatically**.

No IP addresses, subnet masks, or default gateways were changed as part of this DNS correction.

### 1. Verify DNS Resolution

On CLIENT1, cleared the DNS resolver cache:

```cmd
ipconfig /flushdns
```

Tested external DNS resolution:

```cmd
nslookup www.wikipedia.org
```

Tested internal Active Directory DNS resolution:

```cmd
nslookup techcorp.local
```

**Findings:**
- External website name resolution succeeded.
- Internal domain resolution succeeded.
- `techcorp.local` resolved to `192.168.56.106`.

![DNS Resolution Verified](05-DNS-Resolution-Verified.png)

### 2. Verify Website Access

Opened Microsoft Edge on CLIENT1 and accessed:

`https://www.wikipedia.org`

The website loaded successfully after restoring the DNS configuration.

![Website Access Restored](06-Website-Access-Restored.png)

**Result:** Website access was restored. Both internal and external DNS resolution succeeded following the correction.

## ServiceNow Documentation

**Incident:** `INC0010016`  
**Caller:** Abel Tuter  
**Platform:** ServiceNow Personal Developer Instance  
**Record type:** Incident  
**Category:** Network / DNS  
**Status:** Resolved

The incident was documented retrospectively in ServiceNow to demonstrate realistic L1 ticket handling, including internal work notes, customer-visible communication, and resolution details.

### 1. Incident Record

The incident records the website access failure affecting Abel Tuter on CLIENT1.

The initial description identifies the reported browser error without prematurely attributing the problem to DNS configuration.

![ServiceNow Incident INC0010016](01-ServiceNow-Incident.png)

### 2. Technician Work Notes & Customer Communication

**Internal Work notes**

The technician's documentation follows the investigation and corrective actions chronologically:

1. Reproduced the website access failure in Edge. Wikipedia could not be reached because the server IP address could not be found.
2. Confirmed external IP connectivity using `Test-NetConnection 1.1.1.1 -Port 443`.
3. Reviewed DNS configuration and identified incorrect IPv4 DNS settings on both adapters and an incorrect IPv6 DNS server on the NAT adapter.
4. Confirmed that the default DNS lookup timed out while a direct query to `1.1.1.1` succeeded.
5. Restored the host-only adapter's DNS server to `192.168.56.106` and the NAT adapter's IPv4/IPv6 DNS settings to automatic. Flushed the DNS cache.
6. Verified internal and external DNS resolution and confirmed Wikipedia loaded successfully in Edge. Restored the original Edge Secure DNS setting after testing.

**Customer-visible update**

A concise update was documented explaining that the workstation's DNS configuration had been corrected and access to the affected website was successfully tested.

The customer communication was simulated for the lab. No real employee confirmation or production approval is claimed.

![ServiceNow Work Notes and Customer Comments](07-ServiceNow-WorkNotes-And-Comments.png)

### 3. Incident Resolution

**Root cause:** Incorrect IPv4 and IPv6 DNS server settings on CLIENT1 prevented normal website name resolution.

**Corrective action:** Restored the host-only adapter's preferred DNS server to `192.168.56.106` and returned the NAT adapter's IPv4/IPv6 DNS configuration to automatic. Flushed the DNS resolver cache.

**Verification:** External and internal DNS lookups succeeded, `techcorp.local` resolved to `192.168.56.106`, and `www.wikipedia.org` loaded successfully in Microsoft Edge.

The incident was marked **Resolved** following successful technical verification in the controlled lab.

![ServiceNow Incident Resolution](08-ServiceNow-Resolution.png)
