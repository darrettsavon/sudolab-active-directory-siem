# SudoLab | Stage 9.4 — Authentication Auditing and Group Policy Repair

**Author:** Darrett Timmons  
**Environment:** Authorized, isolated Active Directory home lab in Oracle VirtualBox  
**Verification date:** December 29, 2026  
**Status:** Complete — effective auditing verified on domain controller and member workstation

## Objective

Deploy centralized authentication auditing to provide the Windows Security event telemetry needed for identity investigations and incident response. Validate the actual endpoint audit configuration rather than relying solely on a successful Group Policy refresh.

## Environment and policy scope

- Domain: `sudolab.test` (`SUDOLAB`)
- Domain controller: `SUDODC01` (VirtualBox: SudoDirectory), Windows Server 2022
- Domain-joined workstation: `TARGET-PC` (VirtualBox: Demo), Windows 10
- Group Policy Object (GPO): `SudoLab-Authentication-Auditing`
- GPO GUID: `e72aa27b-2d44-4c95-aec5-605c859c4eba`
- Linked Organizational Units (OUs): `OU=Domain Controllers,DC=sudolab,DC=test` and `OU=Workstations,OU=SudoLab,DC=sudolab,DC=test`.

## Intended and effective audit baseline

| Advanced audit subcategory | Intended setting | SUDODC01 verified | TARGET-PC verified |
|---|---|---|---|
| Logon | Success and Failure | Pass | Pass |
| Account Lockout | Failure | Pass | Pass |
| Other Logon/Logoff Events | Success and Failure | Pass | Pass |
| User Account Management | Success and Failure | Pass | Pass |
| Kerberos Authentication Service | Success and Failure | Pass | Pass |
| Credential Validation | Success and Failure | Pass | Pass |

The appropriate security event types and their locations depend on each machine's authentication role. Policy verification is not yet evidence that every event has been generated or ingested into Splunk; those are separate planned exercises.

## Incident: GPO listed as applied, but auditing was disabled

The GPO was visible in Resultant Set of Policy (RSoP) output, and `gpupdate /target:computer /force` reported success. However, `auditpol /get /category:*` showed No Auditing for all six intended subcategories. This left an intended detective security control ineffective.

### Investigation and findings

| Layer | Verification | Finding |
|---|---|---|
| Scope | `gpresult /scope computer /r` | Custom GPO listed as applied on SUDODC01 |
| Policy precedence safeguard | `SCENoApplyLegacyAuditPolicy` under the Lsa registry key | Value `1`; advanced policy override enabled |
| Policy content | GPO's `Machine\Microsoft\Windows NT\Audit\audit.csv` in SYSVOL | All six settings present with expected numeric values (3 = Success and Failure; 2 = Failure) |
| Audit processing | Security-Audit-Configuration-Client operational event log | Earlier Event 102 entries listed the GPO; most recent visible entry had no applicable GPO listed |
| Active Directory metadata | `gPCMachineExtensionNames` on the GPO's directory object | Security Settings extension present, Audit Configuration Client-Side Extension (CSE) absent |

**Confirmed cause of ineffective audit configuration:** the required audit CSE identifier was absent from the GPO metadata despite the audit CSV existing. Windows could therefore receive the GPO without invoking its audit configuration extension. The reason the extension originally disappeared was not established; the lab experienced freezes and restarts, but causation was not demonstrated.

## Remediation

1. Backed up the affected GPO to `C:\SudoLab-GPO-Backup` using `Backup-GPO` before modifying metadata. Backup receipt ID: `17f35d78-028b-4fab-8f3d-6490b17e63d6`.
2. Read the existing extension list and preserved it rather than overwriting the existing Security Settings extension.
3. Added the audit extension pair only if missing: `{F3CCC681-B74C-4060-9F26-CD84525DCA2A}{0F3F3735-573D-9804-99E4-AB2A69BA5FD4}`.
4. Re-read the metadata to confirm both extension pairs were present.
5. Refreshed computer Group Policy and verified actual audit policy on SUDODC01, including after a restart.
6. Repeated policy refresh and verification on TARGET-PC using the local administrator account `TARGET-PC\LabAdmin` for elevation, without granting administrator rights to the standard domain user Alex Morgan.

This was a targeted metadata repair in a home lab, not a routine method of configuring advanced audit policy. In a production environment, follow change control, obtain approval, test and back up the GPO, and use supported administration workflows before considering direct directory metadata changes. No security controls were deliberately disabled to resolve the audit fault.

## Validation commands

Run in an elevated PowerShell session on the machine being validated, one complete command per line:

```powershell
hostname
gpupdate /target:computer /force
Start-Sleep -Seconds 15
gpresult /scope computer /r | Select-String "SudoLab-Authentication-Auditing"
auditpol /get /category:* | Select-String "Credential Validation|Kerberos Authentication Service|User Account Management|Account Lockout|Other Logon/Logoff Events|^\s+Logon\s"
```

Both endpoints returned the six intended settings. `gpresult` confirmed GPO scope; `auditpol` confirmed effective auditing. These validate policy deployment, not yet operational event generation or Security Information and Event Management (SIEM) ingestion.

## Evidence inventory

Original screenshots preserved in the conversation / saved image files. These are references to source evidence, not bundled image attachments. Suggested GitHub evidence captions:

| Screenshot filename | Evidence |
|---|---|
| `image(20261229-195639).webp` | Domain controller RSoP includes authentication auditing GPO |
| `image(20261229-200536).webp` | Advanced override value and six saved audit CSV rows |
| `image(20261229-201545).webp` | Effective No Auditing and audit processing event history |
| `image(20261229-202341).webp` | Original missing audit CSE metadata |
| `image(20261229-205622).webp` | Completed GPO backup and targeted repair |
| `image(20261229-210407).webp` | Both metadata pairs and six effective audit settings on SUDODC01 |
| `image(20261229-223453).webp` | Verification on SUDODC01 after restart |
| `image(20261229-224825).webp` | TARGET-PC hostname, local administrator identity, GPO and effective settings |

Redact unnecessary identifiers and personal details before making screenshots public. No passwords are included in this case study.

## Interview-ready account (STAR)

**Situation:** In my Active Directory lab, a centrally deployed authentication auditing policy appeared to apply, but the effective audit policy remained disabled.  
**Task:** Diagnose why the detective controls were not working without bypassing Group Policy or weakening security.  
**Action:** I verified GPO scope, checked the advanced audit override registry value and SYSVOL configuration, examined audit-processing event logs, and inspected the GPO metadata. I identified a missing audit CSE identifier, backed up the GPO, restored the missing extension and refreshed policy.  
**Result:** All six intended audit settings were verified on both Windows endpoints. This taught me to distinguish deployment status from actual security control effectiveness, and to rely on multiple evidence sources before declaring an issue resolved.

## Security+ connections

- **Detective controls:** Authentication and account management auditing supports detection and investigation.
- **Least privilege:** Standard user desktop access remained separate from elevated local administrative tasks.
- **Change management:** Targeted repair after backup; verification before and after.
- **Security monitoring:** Windows Security logs provide upstream telemetry for future log investigation and SIEM correlation.
- **Troubleshooting methodology:** Compare intended versus effective state; isolate scope, content, processing, and metadata before remediation.

## References

- Microsoft Learn: [AuditPol and local security policy results may differ](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/auditpol-local-security-policy-results-differ)
- Microsoft Learn: [Applying Group Policy troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/applying-group-policy-troubleshooting-guidance)
- Microsoft Open Specifications: [Group Policy Audit Configuration Extension — standards assignments](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpac/ac9c8234-d2e8-455d-be76-f84244dd1e58)
- Microsoft Open Specifications: [Group Policy Audit Configuration Extension — background](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpac/8f392809-24f5-4daa-bc93-a74c28d6a4ab)
- Corroborating practitioner example: [Audit Policy by Group Policy: When the Policy Applied but Wasn't Read](https://mulandii.github.io/posts/audit-policy-by-group-policy/)
