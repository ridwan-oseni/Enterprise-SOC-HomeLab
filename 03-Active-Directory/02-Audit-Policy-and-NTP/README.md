# 02 — Advanced audit policy and time synchronisation

**Date:** 22 December 2026

## Objective
Collect useful authentication and account-management audit data with consistent timestamps for SIEM correlation.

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

## Evidence and troubleshooting chronology
![Effective auditing remained No Auditing after initial policy refresh](00-gpo-audit-before-fix.png)

*Effective auditing remained No Auditing after initial policy refresh.*
![Time-service configuration and successful time samples](02-ntp-sync.png)

*Time-service configuration and successful time samples.*
![New GPO-only Group Membership category reports Success](03-gpo-audit-success.png)

*New GPO-only Group Membership category reports Success.*
## Lessons and follow-up
A successful gpupdate does not prove effective auditing; verify with auditpol and actual Security events. Local changes confound attribution of the original issue, and NTP success is not proof that time skew caused it. Later 4625 events were confirmed in [SOC-001](../../04-Wazuh/03-Detection-Engineering/SOC-001-Repeated-Authentication-Failures/). Full policy validation remains pending.
