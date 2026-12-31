# SudoLab — Stage 8: Account lifecycle management

**Checkpoint:** December 26, 2026  
**Environment:** Windows Server 2022 domain controller SUDODC01, Windows 10 domain member TARGET-PC, domain `sudolab.test`.  
**Scope:** Fictional employee accounts in an authorized home lab.

## Case 1: Help desk password reset and policy enforcement

- **Scenario:** Simulate an employee requiring a password reset (Alex Morgan, `alex.morgan`).
- **Action:** Reset the account password using `Set-ADAccountPassword` with an interactive secure prompt, then configure `Set-ADUser -ChangePasswordAtLogon $true`. Server-side verification returned `Enabled=True` and `pwdLastSet=0`.
- **Complication:** The workstation required a password change before sign-in. An attempted new password was rejected for length, complexity or history requirements.
- **Investigation:** Ran `Get-ADDefaultDomainPasswordPolicy` on SUDODC01 to examine the existing domain policy. The precise requirement that caused the rejection was not isolated.
- **Resolution:** Selected a compliant new password without weakening the domain password policy. The workstation displayed a successful password-change confirmation.
- **Verification:** The learner reported the expected PowerShell `whoami` result, `sudolab\alex.morgan`.
- **Outcome:** Employee access restored while maintaining password-policy enforcement.

## Case 2: Employee offboarding

- Disabled the fictional employee Jordan Lee (`jordan.lee`) using `Disable-ADAccount`.
- Removed Jordan's membership from `GG-Operations` using `Remove-ADGroupMember`.
- Confirmed `Enabled=False` and no remaining members in the Operations group.
- The learner initially reported successful login despite account disablement. Possible explanations include a cached domain logon or an existing session; the root cause was not established.
- A later workstation sign-in attempt displayed “Your account has been disabled. Please see your system administrator.”
- **Outcome:** Disabled-account sign-in denial verified. No claim is made that existing sessions were immediately terminated.

## Observed domain password baseline

| Setting | Observed value |
| --- | --- |
| ComplexityEnabled | True |
| MinPasswordLength | 7 characters |
| PasswordHistoryCount | 24 |
| MinPasswordAge | 1 day |
| MaxPasswordAge | 42 days |
| LockoutThreshold | 0 (automatic lockout disabled) |
| LockoutDuration | 30 minutes |
| LockoutObservationWindow | 30 minutes |
| ReversibleEncryptionEnabled | False |

The 30-minute settings do not trigger automatic lockout when the threshold is zero. Review minimum length, rate limiting and account-lockout policy during hardening; consider usability and denial-of-service tradeoffs before modifying domain-wide settings. Review periodic expiration against organizational requirements and current guidance rather than assuming shorter expiration is always better.

## Security+ SY0-701 alignment

- Objective 1.1: preventive technical security controls.
- Objective 4.1: secure baselines and hardening.
- Objective 4.6: Identity and Access Management (IAM), password management, provisioning and deprovisioning.

## Evidence index (original screenshot filenames)

| Evidence | File |
| --- | --- |
| Disabled account denied sign-in | image(20261226-192042).webp |
| Mandatory password change prompt | image(20261226-192411).webp |
| Noncompliant password rejected | image(20261226-192508).webp |
| Default domain password policy inspection | image(20261226-192958).webp |
| Successful password change | image(20261226-193217).webp |

The administrative commands and server-side verification were shown in earlier screenshots in the conversation; their exact saved filenames are not verified here. The final Alex login result was reported by the learner; there is no separate screenshot of that command at this checkpoint. No passwords or credentials are included.

**Stage 8 status:** Complete. Next: Stage 9, Group Policy and workstation security hardening.
