# SudoLab — Stage 11: Account Lockout Investigation and Recovery

**Author:** Darrett Timmons  
**Date:** December 30, 2026  
**Environment:** Authorized private Active Directory / Splunk training lab  
**Status:** Technical exercise complete; account-related Splunk matches verified, detailed individual event counts not captured.

## Executive summary

A controlled authentication failure scenario validated the domain account lockout control. The test started with an enabled, unlocked non-privileged domain account. The workstation reported five incorrect-credential responses (1326), then an explicit account lockout response (1909). The domain controller confirmed the account was locked and recorded a Windows Security event identifying the workstation. Access was later restored and the account's identity was verified. A historical search in Splunk located 68 account-related events.

This was a simulated incident, not unauthorized access or a real attack.

## Case details

| Attribute | Observation |
|---|---|
| Test account | `SUDOLAB\test.lockout` |
| Account display name | Lockout Test |
| Workstation | TARGET-PC / Demo |
| Domain controller | SUDODC01 / SudoDirectory |
| Configured baseline | 5 failed attempts; 15-minute lockout and counter reset window |
| Initial account state | Enabled=True; LockedOut=False |
| Incident state | Enabled=True; LockedOut=True |
| Native Security event | Event ID 4740 |
| Event time | 12/30/2026 4:20:00 PM as displayed by SUDODC01 |
| Caller computer | TARGET-PC |
| Recovery | Successful `whoami` as `sudolab\test.lockout` |
| Final search | 68 matching events; two hosts; four sources |

VM clocks and search display times differ in screenshots; the timestamp above is reported as recorded by the domain controller, not normalized into a synchronized cross-host timeline.

## Evidence-led investigation

### 1. Create and verify the dedicated account

An elevated PowerShell session on SUDODC01 created the test identity using a secure password prompt. No password was recorded in this document.

```powershell
$pw = Read-Host "Enter test account password" -AsSecureString
New-ADUser -Name "Lockout Test" -SamAccountName "test.lockout" -AccountPassword $pw -Enabled $true
Get-ADUser -Identity "test.lockout" -Properties LockedOut | Select-Object Name,SamAccountName,Enabled,LockedOut
```

![Enabled and initially unlocked test account](../evidence/stage11-account-created.webp)

### 2. Trigger the control safely

The lab workstation remained signed in as fictional standard user Alex Morgan. The dedicated account was used for a bounded manual authentication test; neither the standard user nor administrator credentials were intentionally failed.

The workstation displayed five errors 1326 and then error 1909. The command initially contained a harmless executable typo (`cmb.exe` rather than `cmd.exe`); credential validation rejected the attempts before a process could launch. The typo was corrected during recovery verification.

![Rejected logons and account lockout response](../evidence/stage11-failed-authentication.webp)

![Domain controller account state: locked out](../evidence/stage11-account-locked.webp)

### 3. Inspect the Windows Security event

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security';Id=4740} -MaxEvents 1 | Format-List TimeCreated,Id,Message
```

Event ID 4740 identified `test.lockout` as the locked account and `TARGET-PC` as the caller computer. This is the strongest evidence of the specific incident. It confirms the security control generated a detective record when enforcing the preventive lockout policy.

![Event 4740 recorded on the domain controller](../evidence/stage11-event-4740.webp)

### 4. Verify recovery

Recovery testing launched a new process using the dedicated test user's correct credentials:

```powershell
runas /user:SUDOLAB\test.lockout cmd.exe
```

```cmd
whoami
```

The result was `sudolab\test.lockout`. The lockout suspension was no longer preventing authentication. Whether the 15-minute duration expired automatically or an administrator explicitly unlocked the account was not confirmed, so the report does not attribute recovery to either method.

![Successful alternate-user command prompt](../evidence/stage11-recovery.webp)

### 5. Locate related events in Splunk

Initial searches for the test account in the `endpoint` index and Windows Security source returned zero events. The workstation receiver connectivity test to TCP 9997 succeeded and SplunkForwarder reported Running. The broad workstation Security search initially returned the same 37 events observed earlier, composed of one 4624 event and 36 5379 events; those were not shown to be incident-specific. The Splunk health panel showed a resource usage warning while the Index Processor was green, and the health status later returned to green. A targeted forwarder restart did not immediately produce matches. The domain controller's narrow EventCode=4740 search also returned zero results at that observation.

A final historical search in Splunk Enterprise succeeded:

```spl
index=* "test.lockout"
```

The search was set to **All time** (historical, not real-time). Results: **68 matching events**, with the visible field summary showing **2 hosts**, **4 sources**, and **4 sourcetypes**. The displayed first matching raw event was Sysmon XML. Other matching event types were not individually enumerated in the final screenshot.

![Final historical Splunk search](../evidence/stage11-68-events.webp)

The exact reason earlier searches returned zero results is not established. The broader index and source scope, historical search selection, and restored connectivity after phased VM operation are relevant observations, not proven root causes.

## Interpretation and disposition

| Question | Answer |
|---|---|
| Did the preventive control enforce a lockout? | Yes; both workstation rejection and Active Directory state confirmed it. |
| Was the incident recorded by an active security audit control? | Yes; native Event ID 4740 was captured. |
| Which identity and workstation were involved? | test.lockout and TARGET-PC, respectively. |
| Was access restored? | Yes; alternate-user session identity verified. |
| Was related telemetry searchable in Splunk? | Yes; 68 historical matches across two hosts and four sources. |
| Was the specific 4740 event individually proven to have arrived in Splunk? | No; that event was confirmed in the native Windows log only. |
| Was malicious intent or actual compromise established? | No; this was a controlled exercise with a known test identity. |

**Disposition:** Controlled lab incident, no unauthorized compromise. No additional attempts were made to manufacture positive SIEM results after the outcome was confirmed. Further individual event correlation and alert validation would extend the project.

## Lessons and professional application

- Separate configured policy from effective controls and observed outcomes.
- Validate identity state, native event records and centralized telemetry independently.
- Treat broad search matches as investigative leads, not confirmed attack counts.
- Use dedicated non-privileged lab identities and preserve normal administrator access.
- Document exact findings, uncertainty and successful recovery rather than overstate the evidence.
- In a production investigation, obtain authorization, validate requester identity before recovery, review suspicious source activity, preserve evidence, and follow the organization's incident response process.

## Vendor references

- [Microsoft: Account lockout threshold](https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/account-lockout-threshold)
- [Microsoft: Event 4740 — account lockout](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4740)
- [Microsoft: Event 4776 — credential validation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4776)
- [Splunk: Windows event log collection](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.4/get-windows-data/monitor-windows-event-log-data-with-splunk-enterprise)
