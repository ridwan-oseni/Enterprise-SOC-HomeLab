# 06 — Roadmap and next steps

## Firewall baseline and outstanding checks

- [x] Add explicit ADMIN_HOST → LAN address TCP/443 and verify fresh management session.
- [x] Disable broad default LAN IPv4 and IPv6 passes.
- [ ] Confirm anti-lockout rule is absent after the change and test non-admin management denial; retain console recovery.
- [ ] Confirm required administrative access to DC01 and WAZUH01, with narrowly scoped ports.
- [ ] Review WAN reserved-network settings for VMware private NAT and verify no incoming management exposure.
- [ ] Check DNS Resolver, NTP, outbound NAT, IPv6 and state handling.
- [x] Save a new private configuration backup (user-confirmed); never commit config.xml.
- [ ] Capture post-correction WORKSTATIONS screenshot and confirm SOC web rule description.

## Historical plan: Windows Server

Create DC01 on VMnet3 only, with static IP 10.10.20.10/24 and gateway 10.10.20.1. Confirm installation media, DNS design and AD domain before promotion. Add firewall exceptions only as justified.

## Current milestone (27 December 2026)

- [x] DC01 AD DS/DNS and WS01 domain join, secure channel and domain sign-in.
- [x] WAZUH01 deployed, DC01 agent enrolled; Windows Security and Sysmon ingestion verified.
- [x] SOC-001, SOC-002 and SOC-003 replay queries and alerts validated.
- [ ] Restore/verify rolling windows and run live positive and negative controls.
- [ ] Verify WS01 Wazuh enrolment, PowerShell 4104 and alert notifications.
- [ ] SOC-004: domain account creation (Windows 4720), then privileged-group changes, service creation, discovery and log-clearing detections.

See [Wazuh detection engineering](04-Wazuh/03-Detection-Engineering/README.md).

## Original planned deliverables

| Stage | Planned deliverables |
|---|---|
| Windows Server | DC01 static addressing, AD DS, DNS, Group Policy; confirm AD domain naming |
| Windows workstation | DHCP lease, domain join, policy application, endpoint logging |
| Wazuh | WAZUH01 deployment; verify version/resource requirements; enable only required agent ports |
| Monitoring | Agent enrolment and log ingestion, firewall logging, timestamp correlation |
| Investigations | Authorised test events; alert triage, evidence, severity, response, lessons learned |
| Final validation | Complete traffic matrix, remediation, security review, updated documentation |

Each stage will contain implementation evidence, troubleshooting and dated test results. No planned outcome is reported as complete.
