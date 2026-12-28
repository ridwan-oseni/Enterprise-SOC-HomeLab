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

## Advanced security auditing

A dedicated GPO-DC-Security-Auditing was linked to the Domain Controllers OU. The applied GPO appeared in gpresult, the advanced audit CSV existed in SYSVOL, and the legacy audit override registry value was 1. Despite successful policy refresh and a restart, the original effective audit policy initially showed No Auditing.

A controlled local test enabled Logon success and failure with auditpol and confirmed it survived a policy refresh. The selected baseline was then enabled locally:

| Subcategories | Intended auditing |
|---|---|
| Credential Validation; Kerberos Authentication Service; Kerberos Service Ticket Operations; User Account Management; Logon | Success and Failure |
| Computer Account Management; Security Group Management; Logoff; Special Logon; Process Creation; Audit Policy Change; Authentication Policy Change | Success |
| Account Lockout | Failure |

Security event 4624 (successful logon) was observed. Event 4625 (failed logon) was not demonstrated. Group Policy operational event 6314 reported failed bandwidth estimation but processing continued; this alone does not establish the original audit issue's cause.

## NTP configuration

pfSense had an active upstream NTP peer. The SERVERS interface rule ALLOW_DC01_NTP permits IPv4 UDP from DC01 (any source port) to the SERVERS interface address (10.10.20.1), destination port 123, above the private-network block.

An initial stripchart test timed out (0x800705B4). Later tests returned valid offsets; the precise reason for the initial timeout was not confirmed.

On DC01:

    w32tm /stripchart /computer:10.10.20.1 /dataonly /samples:5
    w32tm /config /manualpeerlist:"10.10.20.1,0x8" /syncfromflags:manual /reliable:yes /update
    Restart-Service W32Time
    w32tm /resync /rediscover
    w32tm /query /source
    w32tm /query /status
    w32tm /stripchart /computer:10.10.20.1 /dataonly /samples:5

Results: source 10.10.20.1, stratum 3, leap indicator 0, successful synchronisation at 20:51:16. Measured offsets fell from approximately +1.139 seconds to +0.547–0.508 seconds.

Time hierarchy planned: upstream NTP → pfSense → DC01 (PDC emulator) → domain workstation.

### GPO-only follow-up test

After NTP synchronisation, Group Membership auditing was newly configured for Success in the GPO, followed by:

    gpupdate /target:computer /force
    auditpol /get /subcategory:"Group Membership"

Effective result: Success. This demonstrates application of the tested GPO-only setting. It does **not** establish that time skew caused the earlier failure or that every previously configured audit subcategory is centrally managed. Previous local changes confound such a conclusion.

## Next verification and deployment

- Review the complete effective audit policy and GPO precedence; recheck after a policy refresh and restart.
- Rerun dcdiag /q after the historical DFSR event window has elapsed.
- Deploy one supported domain-join-capable Windows workstation on VMnet4, configure DC01 as its DNS server and verify the permitted AD routes.
- Join the domain, move its computer object into Workstations, validate authentication and domain time.
- Configure endpoint auditing and Sysmon, forward events to Wazuh, and validate successful and failed logon detections before expanding.

This record describes observed lab results; no credentials, DSRM passwords, machine identifiers or upstream public NTP peer addresses are included.


## Evidence addendum — 28 December 2026

Historical screenshots recovered from the implementation record. The later milestone confirmed WS01 domain join; see [09 — monitoring](09-wazuh-detection-engineering.md). Earlier pending items in this journal describe the state at that time.

- [00-gpo-audit-before-fix](../screenshots/v04-active-directory-00-gpo-audit-before-fix.png) — Initial audit check: policy refresh succeeds, but three subcategories still show No Auditing.
- [01-ou-structure](../screenshots/v04-active-directory-01-ou-structure.png) — AD organisational units and group structure.
- [02-ntp-sync](../screenshots/v04-active-directory-02-ntp-sync.png) — Windows time service reconfigured and verification samples returned.
- [03-gpo-audit-success](../screenshots/v04-active-directory-03-gpo-audit-success.png) — GPO-only Group Membership auditing reports Success after refresh.
- [01-dns-and-ad-port-tests](../screenshots/v04-endpoint-01-dns-and-ad-port-tests.png) — DNS resolution, AD service discovery and successful TCP connectivity tests.
- [02-domain-join](../screenshots/v04-endpoint-02-domain-join.png) — Windows workstation reports PartOfDomain = True.

