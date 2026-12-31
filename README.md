# SudoLab — Active Directory Security & SIEM Home Lab

**Darrett Timmons · Independent hands-on cybersecurity and IT administration project · November–December 2026**

I built a Windows Active Directory domain in Oracle VirtualBox, administered fictional employee identities, implemented Group Policy security controls, and integrated Windows and Sysmon telemetry with a centralized Splunk Enterprise instance. The capstone simulated repeated failed authentication against a dedicated test account, verified account lockout on the domain controller, restored access, and located related events in Splunk.

> **Scope:** Authorized training environment using fictional accounts and a private virtual network. This is a portfolio lab, not a production deployment or a report of a real compromise.

## Results at a glance

| Verified outcome | Result |
|---|---|
| Password baseline | Minimum length increased from 7 to 16 characters |
| Account lockout | 5-attempt threshold; 15-minute duration and observation window |
| Session protection | Workstation inactivity lock verified at 600 seconds |
| Authentication auditing | Six subcategories verified on both Windows hosts after a GPO repair |
| Centralized ingestion | 986 events across two hosts at the Stage 10 checkpoint |
| Incident investigation | Windows Event ID 4740 identified `test.lockout` and `TARGET-PC` |
| Recovery | Successful authentication confirmed by `whoami` as the test account |
| SIEM investigation | 68 matching account-related events across two hosts and four sources in a historical search |

Event counts are observed search results, not throughput or attack counts. Individual incident event-ID counts in Splunk were not captured. Recovery was verified; the precise unlock method was not confirmed.

## Lab architecture

```mermaid
flowchart LR
    subgraph LAB["VirtualBox private NAT network · 192.168.10.0/24"]
        DC["SUDODC01<br/>Windows Server 2022<br/>192.168.10.5<br/>AD DS + DNS"]
        PC["TARGET-PC<br/>Windows 10<br/>192.168.10.100<br/>Domain member + Sysmon"]
        SPL["Ubuntu-Splunk<br/>192.168.10.10<br/>Splunk Enterprise 10.6.1.1<br/>endpoint index"]
        PC <-->|"Domain authentication / GPO / DNS"| DC
        DC -->|"Universal Forwarder · TCP 9997"| SPL
        PC -->|"Universal Forwarder · TCP 9997"| SPL
    end
```

| Component | Function |
|---|---|
| SudoDirectory (SUDODC01) | Active Directory Domain Services (AD DS), domain name system (DNS), identity administration, Group Policy, Security event logging |
| Demo (TARGET-PC) | Domain-joined Windows endpoint, standard user workflow, local administrator elevation, Sysmon and Windows logs |
| Ubuntu-Splunk (`splunk`) | Splunk indexer and search interface; web interface TCP 8000; receiver TCP 9997 |
| Kali Linux | Separate lab VM, not required for the final controlled lockout exercise |

Domain: `sudolab.test` · NetBIOS domain: `SUDOLAB`. VirtualBox NAT network gateway: `192.168.10.1`. Host: Windows 11 ThinkPad, 16 GB RAM; VMs were phased to manage resource pressure rather than running every system concurrently.

## Project implementation

| Milestone | Work performed and evidence |
|---|---|
| Foundation | Virtual networking, Windows Server domain controller, workstation join, Ubuntu Splunk, Sysmon and Universal Forwarder |
| Access management | Fictional employee identities, group membership, shared-resource access checks, password reset, employee offboarding |
| Group Policy and hardening | Password and lockout settings, inactivity lock, authentication auditing, server maintenance notification policy |
| Centralized logs | Configured receiving port and both forwarders; validated Windows Security, Application and Sysmon data in `endpoint` |
| Incident response | Created a non-privileged test account, generated controlled authentication failures, identified lockout, verified recovery, searched related evidence |
| Documentation | Compiled the case studies, selected screenshots, queries, and technical limitations in this repository |

## Case studies

1. [Account lifecycle: password reset and employee offboarding](docs/sudolab-stage-08-account-lifecycle-case-study.md)
2. [Group Policy hardening and server maintenance](docs/sudolab-stage-09-group-policy-hardening-and-maintenance.md)
3. [Authentication auditing: troubleshooting a GPO processing fault](docs/sudolab-stage-09-04-authentication-auditing-case-study.md)
4. [Centralized Windows telemetry with Splunk](docs/sudolab-stage-10-splunk-integration.md)
5. [Account lockout incident investigation and recovery](docs/sudolab-stage-11-incident-investigation.md)

### 1. Troubleshooting an ineffective security policy

Group Policy refresh succeeded and the custom audit GPO was listed as applied, but `auditpol` showed No Auditing. I checked scope, the advanced audit override, the saved audit CSV in SYSVOL and directory metadata. After backing up the GPO, I restored its missing Audit Configuration Client-Side Extension metadata and verified the six intended settings on both endpoints. The original reason for the missing metadata was not established.

![Workstation effective authentication audit policy after repair](evidence/stage09-workstation-auditing.webp)

### 2. Centralized security logging

I installed and configured the forwarder on SUDODC01, verified its digital signature, enabled Windows Security log collection, and validated both Windows hosts in the same index.

| Host | Log source | Events |
|---|---|---:|
| SUDODC01 | Windows Security | 863 |
| Target-PC | Windows Application | 4 |
| Target-PC | Windows Security | 37 |
| Target-PC | Sysmon | 82 |
| **Total** | | **986** |

![Splunk ingestion validation for both Windows endpoints](evidence/stage10-986-events.webp)

### 3. Simulated authentication incident

A dedicated test account received five incorrect-password responses followed by an explicit lockout response. Active Directory reported `LockedOut=True`. The Security log on SUDODC01 recorded Event ID 4740 with the affected account and caller computer. I then confirmed restored access using a successful alternate-user command session.

![Windows Security event 4740 identifying affected account and originating workstation](evidence/stage11-event-4740.webp)

The final historical lookup in Splunk returned 68 events mentioning `test.lockout` across two hosts and four sources. Earlier narrow queries returned no matching events; the exact cause of the initial missing matches was not proven. The 4740 event's presence is independently verified in the native Windows log, not individually verified in Splunk.

![Historical Splunk search for the test account](evidence/stage11-68-events.webp)

## Useful verification and investigation queries

**Windows PowerShell — read-only configuration and event checks**

```powershell
Get-ADDefaultDomainPasswordPolicy
gpresult /scope computer /r
auditpol /get /category:*
Get-ADUser -Identity "test.lockout" -Properties LockedOut | Select-Object Name,Enabled,LockedOut
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 1 | Format-List TimeCreated,Id,Message
Get-Service -Name SplunkForwarder
```

**Splunk Search Processing Language (SPL)**

```spl
index=endpoint | stats count by host source sourcetype
```

```spl
index=* "test.lockout"
```

For the second query, historical **All time** was selected. Additional event-ID aggregation is a follow-up option, not a claim of results already obtained:

```spl
index=endpoint source="WinEventLog:Security" "test.lockout" | stats count by host EventCode
```

## Skills demonstrated

- Active Directory administration and identity lifecycle management
- Identity and Access Management (IAM), role separation, least privilege, password and session controls
- Group Policy Object (GPO) administration, scope and effective-policy verification
- PowerShell and Windows event log investigation
- Windows and Linux service management, TCP connectivity troubleshooting
- Splunk Universal Forwarder, Sysmon, data inputs, index validation and SPL searches
- Incident investigation, recovery validation, evidence collection and documentation

## Limitations and next improvements

- Resource constraints required staged VM operation. This is not an availability-tested or production-sized architecture.
- The exact cause of all zero-result searches was not established. Real-time versus historical search selection and interrupted forwarding were relevant observations.
- No claim is made that the 68 matches are failures, that every expected incident event arrived, or that a scheduled alert was deployed.
- Automatic versus administrator-initiated unlock was not recorded conclusively.
- Transport encryption and production certificate validation, HTTPS for Splunk Web, least-privilege service design, alerting and retention testing are future hardening opportunities.
- The maintenance policy configuration was verified, but its behavior during a subsequent live update cycle was not measured.

See [evidence index](evidence/README.md) for selected original screenshots and provenance. The earlier case studies reference additional originals retained separately. Review screenshots and identifiers before publishing publicly; all accounts shown are fictional lab identities and passwords are not included.

## Professional relevance

This project connects help-desk identity support, systems administration, security operations and technical troubleshooting: I built and validated preventive and detective controls, used multiple evidence sources when a configuration appeared correct but was ineffective, and investigated a controlled authentication incident through recovery.

**Completion:** Technical exercises concluded December 30, 2026; portfolio compiled from verified results.
