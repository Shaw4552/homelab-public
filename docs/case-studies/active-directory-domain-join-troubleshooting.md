# Active Directory workstation enrollment troubleshooting

## Context
Personal virtualized training lab: Windows Server AD DS and DNS, Windows 11 client, Proxmox and a dedicated lab network. Guided practical exercise, not production employment.

## Investigation and remediation
- Verified AD DNS SRV records, domain controller discovery, and TCP connectivity to LDAP (389) and Kerberos (88).
- Observed approximately two hours of clock offset and an initially unsynchronized Windows Time service. Corrected time-zone configuration and configured temporary synchronization to the domain controller. Subsequent status showed leap indicator 0 and stratum 3.
- Initial domain join returned a username/password error. Re-entering domain administrator credentials securely succeeded; the precise reason for the initial rejection was not established.
- Restarted the workstation, verified domain membership and secure channel, then restored domain hierarchy time synchronization.

## Validation (observed December 14, 2026)
```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name,Domain,PartOfDomain
Test-ComputerSecureChannel -Verbose
w32tm /query /source
```
Observed: PartOfDomain=True; secure channel=True; time source=domain controller FQDN; resync successful.

## Remaining checks
Employee interactive sign-in, computer OU placement, guest agent and security review. Independent proficiency and delayed retention not yet assessed.

## Lesson
Validate DNS, connectivity, time and credentials separately. A successful join is not sufficient without post-restart verification. Use authorized delegated credentials where available and never publish passwords or internal identifiers.
