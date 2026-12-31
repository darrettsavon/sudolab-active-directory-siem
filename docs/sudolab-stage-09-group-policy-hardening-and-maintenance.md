# SudoLab | Stage 9 — Group Policy and Security Hardening

**Author:** Darrett Timmons  
**Environment:** Authorized Active Directory home lab in Oracle VirtualBox  
**Stage verification:** December 29, 2026  
**Status:** All five configuration milestones verified; maintenance operations and security event generation are separate planned exercises.

## 1. Domain password and lockout baseline

Default Domain Policy was hardened and verified using the effective domain policy, not just the Group Policy Management Editor.

| Setting | Before | After |
|---|---:|---:|
| Minimum password length | 7 | 16 |
| Lockout threshold | 0 (disabled) | 5 invalid attempts |
| Lockout duration | 30 minutes, inactive while threshold 0 | 15 minutes |
| Lockout observation window | 30 minutes | 15 minutes |
| Password history | 24 | 24 (unchanged) |
| Complexity | Enabled | Enabled (unchanged) |
| Reversible encryption | Disabled | Disabled (unchanged) |
| Maximum password age | 42 days | 42 days (unchanged) |
| Minimum password age | 1 day | 1 day (unchanged) |

Enabled the policy that relaxes the legacy minimum password length limit to permit the 16-character setting. Verified with `Get-ADDefaultDomainPasswordPolicy` after refreshing policies on SUDODC01. The five-attempt threshold is a lab choice for later lockout investigation, not a universal production recommendation. The retained complexity and periodic expiry settings were not claimed to be fully aligned with current NIST password guidance.

Earlier account-lifecycle evidence included an administrator-initiated reset for Alex Morgan, forced password change, a rejected password-change attempt and subsequent success; Jordan Lee was disabled and removed from the Operations group and eventually received an explicit disabled-account sign-in error. These scenarios preceded the strengthened baseline; they do not establish a lockout test under the new policy. A pre-change backup of the Default Domain Policy was not confirmed.

## 2. Workstation inactivity locking

- GPO: `SudoLab-Workstation-Security`
- Target: `OU=Workstations,OU=SudoLab,DC=sudolab,DC=test`
- Registry policy: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `InactivityTimeoutSecs` (DWORD) = `600`.
- Verification: `gpresult` listed the GPO on TARGET-PC; effective registry value returned 600; user confirmed the workstation locked after ten minutes.

Together, the inactivity control and separation of standard domain users from local administrative elevation demonstrate least privilege and session protection.

## 3. Authentication auditing

Created `SudoLab-Authentication-Auditing` and linked it to Domain Controllers and Workstations OUs. Verified all six intended audit subcategories on both SUDODC01 and TARGET-PC. A real configuration issue required a GPO backup and targeted restoration of missing Audit Client-Side Extension metadata. The cause of the missing metadata itself was not confirmed.

Detailed troubleshooting evidence and interview narrative are preserved in the companion case study saved during Stage 9.4. Audit policy enforcement is confirmed, but generating and forwarding specific events is still planned.

## 4. Corporate patch management — availability and security

### Problem and observed evidence

SudoDirectory experienced repeated sluggishness and freezes. One Task Manager sample inside the server showed Windows Update using 40.9% CPU, MoUSO Core Worker Process 10%, and Microsoft Defender 11.5%, while overall CPU utilization was 91%. A later restart had been stalled on the Update Orchestrator Service shutdown screen for over an hour. Updates were a plausible contributor to the bottleneck, not an established sole cause of every freeze.

After one maintenance restart, core domain services (NTDS, DNS and Netlogon) were Running and `dcdiag /test:Advertising` passed Connectivity and Advertising. These checks are useful examples of post-maintenance service verification, not evidence of a full production recovery exercise.

The Windows 11 ThinkPad host also showed 97% CPU and 87% memory utilization while running VirtualBox, Chrome and a separate native Splunk service. A later snapshot showed 54% CPU and 84% memory, and the native Splunk process was no longer among top consumers. That observed reduction occurred before deploying the update policy; it must not be attributed to the maintenance GPO. Permanent resolution of host resource contention was not demonstrated.

### Implemented control

- GPO: `SudoLab-Server-Maintenance`
- GUID: `903cb09d-1487-40e1-8d9c-f849bfbe63b2`
- Scope: `OU=Domain Controllers,DC=sudolab,DC=test`
- Link enabled: True; enforced: False; link order: 3 at creation.
- Registry policy key: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`
- `NoAutoUpdate` (DWORD): `0` — automatic updates remain enabled.
- `AUOptions` (DWORD): `7` — Windows Server automatically downloads applicable updates and notifies for installation and restart.

This controls installation and restart workflow; it does not prevent background update scans and downloads. The policy does not automatically schedule a maintenance window or establish patch compliance deadlines. No Windows Update or antivirus service was disabled to implement this policy.

### Implementation commands (completed)

Run in elevated PowerShell on `SUDODC01` as `SUDOLAB\Administrator`. Each line is a complete command. Do not recreate an existing GPO or duplicate a link if rerunning a verification exercise.

```powershell
$gpo = "SudoLab-Server-Maintenance"
New-GPO -Name $gpo
$key = "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU"
Set-GPRegistryValue -Name $gpo -Key $key -ValueName "NoAutoUpdate" -Type DWord -Value 0
Set-GPRegistryValue -Name $gpo -Key $key -ValueName "AUOptions" -Type DWord -Value 7
New-GPLink -Name $gpo -Target "OU=Domain Controllers,DC=sudolab,DC=test"
gpupdate /target:computer /force
gpresult /scope computer /r | Select-String "SudoLab-Server-Maintenance"
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU" | Select-Object NoAutoUpdate,AUOptions
```

### Verification and outcome

`gpupdate` reported success; `gpresult` displayed `SudoLab-Server-Maintenance`; corrected registry query returned `NoAutoUpdate = 0` and `AUOptions = 7`. An initial registry query failed because the `Policies` segment had been omitted. Correcting the path resolved the verification error without changing the policy.

Policy deployment and effective registry values are verified. A live update installation/restart under the new policy has not yet been observed, so no claim is made that it prevented downtime or improved CPU usage.

### Proposed lab maintenance protocol (operational plan, not an automatic schedule)

1. Review available updates regularly, prioritize critical/security updates according to risk, and plan a maintenance window when the lab is not actively in use.
2. Confirm available host resources, review update information and confirm an appropriate recovery plan or supported backup for the domain controller.
3. Announce the maintenance window in a production scenario. Install approved updates and restart manually during the window; handle urgent fixes outside that schedule when justified by risk.
4. Validate core services and connectivity after restart:

```powershell
Get-Service NTDS,DNS,Netlogon
dcdiag /test:Advertising
```

5. Review update history and record the change, result, and any exceptions. Verify that domain logon and the relevant security controls still operate. Production systems require separate change approval, recovery, service redundancy, deployment rings, and compliance monitoring tailored to requirements.

## 5. Evidence and follow-up

| Saved screenshot filename | Evidence |
|---|---|
| `image(20261229-230206).webp` | Maintenance GPO registry values configured; AD/SYSVOL computer versions match |
| `image(20261229-230906).webp` | GPO linked and listed as applied; incorrect registry path identified |
| `image(20261229-231127).webp` | Correct effective update policy: 0 and 7 |
| `image(20261229-224825).webp` | Workstation authentication auditing validation |
| `image(20261229-212601).png` | Physical-host resource contention (97% CPU, 87% memory) |
| `image(20261229-213818).webp` | Later physical-host performance snapshot (54% CPU, 84% memory) |

These evidence filenames refer to images previously supplied by the user, not attachments embedded in this Markdown file. Review and redact unnecessary identifiers and personal details before publishing. No passwords are included.

## Interview and exam relevance

- **Preventive controls:** Password length, authentication rate limits and session locking.
- **Detective controls:** Audit policy and identity event logging.
- **Change management:** Defined GPO scope, backup where applicable, and verification before declaring success.
- **Availability:** Patch windows, controlled reboots, post-maintenance validation, and resource management.
- **Operational lesson:** Scheduling updates is different from disabling updates; configuration success is different from verified operational outcomes.

### Interview-ready example

> In my Windows Server Active Directory lab, unexpected background maintenance and restart delays disrupted my work. I investigated both guest and host resource usage, verified domain services following a restart, then created a server-scoped Group Policy Object to preserve automatic update downloads while requiring administrator notification for installation and restart. I validated both policy application and the effective registry values, and documented a maintenance-window and post-reboot verification procedure. This demonstrated how patch management balances reducing vulnerability exposure with availability and controlled change.

## Reference

- Microsoft Learn: [Manage additional Windows Update settings](https://learn.microsoft.com/windows/deployment/update/waas-wu-settings)
- Microsoft Learn: [Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
