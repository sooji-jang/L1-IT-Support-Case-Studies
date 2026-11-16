

\# Case 03 — Website Access Failure Due to DNS Misconfiguration



\## Incident Summary



A Windows 11 workstation was unable to access a website despite having working network connectivity.



When attempting to open `www.wikipedia.org` in Microsoft Edge, the browser displayed:



> Hmmm... can't reach this page. The server IP address could not be found.



The issue was reproduced in a controlled lab by configuring CLIENT1 with incorrect DNS server addresses.



\*\*Environment\*\*

\- Windows 11 — Domain-joined workstation (CLIENT1)

\- Windows Server 2022 — Active Directory and DNS (DC1)

\- Domain: `techcorp.local`

\- Internal DNS server: `192.168.56.106`

\- VirtualBox networking: Host-only and NAT adapters

\- Affected website: `www.wikipedia.org`



\## Initial Triage \& Basic Checks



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



\## Troubleshooting Flow



```mermaid

flowchart TD

&#x20;   A\["Website cannot be reached"]

&#x20;   B\["Confirm browser error and affected website"]

&#x20;   C\["Check IP configuration and network connectivity"]

&#x20;   D{"External connection by IP works?"}

&#x20;   E\["Investigate network connectivity"]

&#x20;   F\["Test DNS resolution with nslookup"]

&#x20;   G{"Default DNS lookup succeeds?"}

&#x20;   H\["Investigate other website access causes"]

&#x20;   I\["Query alternative DNS server directly"]

&#x20;   J{"Alternative DNS lookup succeeds?"}

&#x20;   K\["Investigate DNS service or connectivity"]

&#x20;   L\["Inspect configured IPv4 and IPv6 DNS servers"]

&#x20;   M\["Incorrect DNS server addresses identified"]

&#x20;   N\["Restore approved DNS configuration"]

&#x20;   O\["Verify internal and external DNS resolution"]

&#x20;   P\["Confirm website loads successfully"]



&#x20;   A --> B --> C --> D

&#x20;   D -->|No| E

&#x20;   D -->|Yes| F --> G

&#x20;   G -->|Yes| H

&#x20;   G -->|No| I --> J

&#x20;   J -->|No| K

&#x20;   J -->|Yes| L --> M --> N --> O --> P

```



\## Investigation \& Findings



\### 1. Website Access Failure



On CLIENT1, attempted to open `https://www.wikipedia.org` in Microsoft Edge.



The website failed to load, and the browser reported that the server IP address could not be found.



This established the visible symptom but did not identify the underlying cause.



!\[Website DNS Error](02-Website-DNS-Error.png)



\### 2. Network Connectivity and DNS Configuration



Checked the workstation's network configuration using:



```cmd

ipconfig /all

```



Tested external connectivity by IP address using PowerShell:



```powershell

Test-NetConnection 1.1.1.1 -Port 443

```



\*\*Finding:\*\* `TcpTestSucceeded : True`



This confirmed that CLIENT1 could establish an external TCP connection without requiring DNS name resolution.



Reviewed configured DNS servers using:



```powershell

Get-DnsClientServerAddress

```



\*\*Findings:\*\*

\- IPv4 DNS: `192.0.2.53`

\- IPv6 DNS: `2001:db8::53`



These were incorrect DNS server addresses deliberately configured for the lab.



Both IPv4 and IPv6 settings were included because the NAT adapter had previously provided a working IPv6 DNS server, allowing name resolution to continue despite the IPv4 misconfiguration.



!\[DNS Server Configuration](03-DNS-Server-Configuration.png)



\### 3. DNS Lookup Comparison



Tested name resolution using the configured DNS server:



```cmd

nslookup www.wikipedia.org

```



\*\*Finding:\*\* The DNS request timed out without returning the website's IP address.



Next, queried an alternative DNS server directly:



```cmd

nslookup www.wikipedia.org 1.1.1.1

```



\*\*Finding:\*\* The query succeeded and returned IPv4 and IPv6 addresses for the website.



This confirmed that DNS resolution worked through an alternative server while CLIENT1's configured DNS servers failed to respond.



The results supported a DNS configuration issue rather than a complete loss of network connectivity.



!\[DNS Lookup Comparison](04-DNS-Lookup-Comparison.png)



\## Resolution \& Verification



In a production environment, DNS settings would be checked against the organization's approved network configuration before making changes.



For this controlled lab, CLIENT1's original DNS settings were restored.



\### Corrective Action



\*\*Ethernet — Host-only adapter\*\*

\- Restored preferred IPv4 DNS server to `192.168.56.106` (DC1).

\- Left the alternate DNS server blank.



\*\*Ethernet 2 — NAT adapter\*\*

\- Restored IPv4 DNS to \*\*Obtain DNS server address automatically\*\*.

\- Restored IPv6 DNS to \*\*Obtain DNS server address automatically\*\*.



No IP addresses, subnet masks, or default gateways were changed.



\### 1. Verify DNS Resolution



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



\*\*Findings:\*\*

\- External website name resolution succeeded.

\- Internal domain resolution succeeded.

\- `techcorp.local` resolved to `192.168.56.106`.



!\[DNS Resolution Verified](05-DNS-Resolution-Verified.png)



\### 2. Verify Website Access



Opened Microsoft Edge on CLIENT1 and accessed:



`https://www.wikipedia.org`



The website loaded successfully after restoring the DNS configuration.



!\[Website Access Restored](06-Website-Access-Restored.png)



\*\*Result:\*\* Website access was restored. Both internal and external DNS resolution succeeded following the correction.



\## ServiceNow Documentation



\*Pending — ServiceNow developer instance unavailable.\*



The opening incident, technician work notes, customer-visible update, and resolution record will be added when the instance is available.



