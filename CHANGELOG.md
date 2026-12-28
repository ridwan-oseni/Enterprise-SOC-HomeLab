# Change history

## 2026-12-28 — Chronological repository structure (v0.5)
- Reorganised the public lab evidence by implementation phase, technology and SOC use case.
- Preserved historical screenshots; added activity-level purpose, method, troubleshooting, lessons and query/trigger files.
- Documentation restructure only; no further detection test claimed.

## 2026-12-28 — Screenshot evidence and validation journal (v0.4.1)
- Published 27 selected, redacted screenshots from the 22–27 December milestones, including AD, NTP, endpoint domain join, restricted Wazuh connectivity, agent enrolment, troubleshooting, and SOC-001–003 query/alert evidence.
- Linked evidence in the README, implementation documentation and screenshot index; preserved original captures privately.
- Documentation-only update; historical results are unchanged. Live rolling-window tests and negative controls remain pending.

## 2026-12-27 — Wazuh and detection engineering (v0.4)
- Verified WS01 domain join and deployed Wazuh 5.0.0 with DC01 agent enrolment; validated Windows Security and Sysmon event ingestion.
- Scoped v5 agent traffic to TCP/1517 and configured Sysmon/PowerShell Operational collection on DC01.
- Built SOC-001 repeated authentication failures, SOC-002 successful login after failures, and SOC-003 encoded PowerShell monitors; each generated a historical replay alert.
- Added detection catalogue, query/trigger logic, triage considerations and transcribed alert evidence.
- To confirm: live rolling-window/negative-control testing, WS01 telemetry, PowerShell 4104, full network isolation checks and notification delivery.

## 2026-12-22 — Active Directory and security auditing (v0.3)
- Deployed Windows Server 2022 DC01, AD DS and DNS for the lab forest.
- Verified DNS, SYSVOL readiness, NetLogons and Advertising diagnostics; recorded historical DFSR warnings for follow-up.
- Created CyberLab OU structure and three fictional standard users.
- Documented audit GPO troubleshooting, effective local audit settings and successful logon event 4624.
- Configured restricted DC01-to-pfSense UDP/123 access and verified Windows time synchronisation.
- Verified newly configured Group Membership auditing via GPO; original issue's root cause and full central audit baseline remain unconfirmed.
- Planned single workstation domain join and Wazuh endpoint integration.

## 2026-12-21 — Firewall baseline (v0.2)
- Restricted management LAN with explicit admin HTTPS access; disabled broad default IPv4/IPv6 pass rules.
- Confirmed successful TCP/443 retest and fresh browser login.
- Reviewed the supplied empty WAN rules list; full rule/NAT exposure review remains pending.
- Saved private firewall configuration backup (user-confirmed).
- Prepared Windows Server deployment; inter-zone and unauthorised access tests remain pending.

## 2026-12-20 — Initial repository snapshot (v0.1)
- Recorded VMware networking, FW01 installation, management ICMP/TCP tests, network interfaces and addressing.
- Documented workstation DHCP and migration selection to Kea.
- Captured IP and port aliases plus initial WORKSTATIONS, SERVERS and SOC policy configuration.
- Recorded troubleshooting, pending validations and deployment roadmap.
- Management LAN hardening and WAN review remain incomplete.

This is a retrospective snapshot, not a claim that historical Git commits were made on each milestone date. Future changes can be recorded as the lab progresses.
