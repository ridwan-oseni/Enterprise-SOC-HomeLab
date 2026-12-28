# 08 — Active Directory, audit policy and time synchronisation

**Milestone:** v0.3 | 22 December 2026 | Windows Server 2022, DC01

## Deployment and validation

DC01 is the first domain controller in the isolated lab forest corp.cyberlab.test (NetBIOS: CORP). It runs on VMware's server network (VMnet3) with 2 vCPUs, 4 GB RAM and a 60 GB virtual disk. The host has 16 GB RAM, so one domain-joined workstation is planned.

| Configuration | Value |
|---|---|
| IPv4 / prefix | 10.10.20.10/24 |
| Gateway / upstream DNS forwarder | 10.10.20.1 (pfSense) |
| DNS client | Local DC DNS (loopback) |
| AD DS | New forest; first DC; global catalog |
| DNS root hints fallback | Disabled |

The server installation ISO was reattached after its file path changed. VMware Tools were installed and Windows Update completed. AD DS and DNS were installed and DC01 promoted.

| Test | Observed result |
|---|---|
| Core services | NTDS, DNS, KDC, Netlogon and DFSR running |
| DC hostname resolution | A record 10.10.20.10 |
| LDAP DC locator SRV | DC01, TCP/389 |
| External DNS | microsoft.com resolved |
| DCDIAG DNS | Passed for DC01 and forest |
| DCDIAG SysVolCheck / NetLogons / Advertising | Passed |
| DCDIAG /q | Historical DFSREvent warning; follow-up required |

Early DFSR errors included events 6104 and 1202, while later events 1206, 4602 and 6018 showed successful DC contact, SYSVOL initialisation and configuration update. The focused tests passed without a manual SYSVOL recovery. The original DFSREvent test looks back over 24 hours; rerun after the window has elapsed. This single-DC lab does not demonstrate replication between multiple DCs.

## Identity design

Created the CyberLab OU with child OUs: Admin Accounts, Disabled Accounts, Security Groups, Servers, Service Accounts, Users and Workstations. No additional departmental nesting is required for the current workstation scope.

Three fictional standard lab users were created with PowerShell, secure password prompts and password change at first sign-in. Enabled users were verified using Get-ADUser: soc.analyst (Security), it.support (IT), finance.user (Finance). No additional administrative membership is implied.

## Evidence
![CyberLab OU hierarchy](01-ou-structure.png)

*CyberLab OU hierarchy.*
## Troubleshooting and lessons learned
The ISO path changed; reattaching it allowed setup to continue. Early DFSR errors were followed by successful SYSVOL initialisation and focused checks, without manual SYSVOL recovery. Rerun the historical DFSREvent test after the event window. DNS and SRV tests validate service discovery; do not claim multi-DC replication in a single-DC lab.
