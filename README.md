# Enterprise SOC HomeLab

**Ridwan Oseni | Cybersecurity · Network Security · Security Operations**

An ongoing VMware-based enterprise-style security lab, designed to develop practical skills in segmented network infrastructure, stateful firewall administration, identity management, endpoint monitoring and incident investigation.

**Status:** active build — segmented network and AD foundation deployed; WS01 domain join verified; Wazuh 5.0.0 and DC01 telemetry operational; three custom monitors validated against historical lab events. Live rolling-window and negative-control tests pending. Last documented: 28 December 2026 (v0.4.1 evidence update).

![Logical network architecture](architecture/network-topology.png)

## Project objectives

- Build separate management, server, workstation and SOC networks.
- Use pfSense to control routed traffic with specific service exceptions, logging and default deny.
- Deploy Windows Server Active Directory, domain-joined endpoints and Wazuh SIEM.
- Validate permitted and denied flows, then practise authorised monitoring and investigations.

## Implementation journal

| Milestone | Status | Documentation |
|---|---|---|
| Lab planning and VMware networking | Configured | [01 — Planning](docs/01-lab-planning.md) |
| pfSense deployment and initial management connectivity | Verified | [02 — Installation](docs/02-pfsense-installation.md) |
| Network interfaces | Configured | [03 — Segmentation](docs/03-network-segmentation.md) |
| Workstation DHCP and Kea selection | Configured; lease test pending | [04 — DHCP](docs/04-dhcp-configuration.md) |
| IP/port aliases and initial routed policies | Configured; traffic tests pending | [05 — Firewall policies](docs/05-firewall-security-policies.md) |
| Management hardening and baseline backup | Configured; HTTPS verified; negative tests pending | [Firewall baseline](docs/07-firewall-baseline.md) |
| Windows Server and Active Directory | Deployed; DNS, SYSVOL readiness and advertising verified | [08 — DC01 deployment](docs/08-active-directory-auditing-ntp.md) |
| Security auditing and NTP | 4624 events observed; NTP and GPO-only Group Membership test passed; full GPO validation pending | [08 — Audit and time validation](docs/08-active-directory-auditing-ntp.md) |
| Windows endpoint | WS01 domain join, secure channel and domain sign-in verified | [09 — Monitoring milestone](docs/09-wazuh-detection-engineering.md) |
| Wazuh and Sysmon telemetry | DC01 enrolled; Security and Sysmon records received | [09 — Monitoring milestone](docs/09-wazuh-detection-engineering.md) |
| Detection engineering | SOC-001 to SOC-003 historical replay alerts validated | [Detection catalogue and evidence](docs/09-wazuh-detection-engineering.md) |

## Detection engineering milestone (27 December 2026)

| ID | Detection | Historical evidence | Severity |
|---|---|---|---|
| SOC-001 | Repeated Windows authentication failures | 6 failure findings; 1 alert | Medium |
| SOC-002 | Successful login after repeated failures | 6 failure + 2 success findings; 1 alert | High |
| SOC-003 | Encoded PowerShell execution | 1 Sysmon process creation event; 1 alert | Medium |

[Read the queries, correlation logic and triage notes](docs/09-wazuh-detection-engineering.md). All activity was authorised and benign. Matching documents may not equal distinct attempts; live controls and continuous detection are pending.

## Evidence highlights

Initial management reachability was verified from Windows: four ICMP replies with zero packet loss, followed by a successful TCP/443 connection. See [connectivity results](testing/connectivity-tests.md).

![Server firewall policy](screenshots/firewall/06-servers-rules.png)

This earlier SERVERS policy screenshot shows a DNS exception, two disabled future Wazuh rules, a logged RFC1918 block, and a restricted HTTP/HTTPS pass rule. A DC01-only NTP exception has since been added. This is evidence of configured rule order, not proof of full enforcement. See the [validation plan](testing/firewall-validation.md).

DC01 passed DNS, SysVolCheck, NetLogons and Advertising diagnostics. Successful logon events were observed (4624). DC01 now uses pfSense for NTP, and a new GPO-only audit setting applied successfully. The original GPO auditing problem's root cause remains unconfirmed; see the [milestone record](docs/08-active-directory-auditing-ntp.md).

## Latest validation evidence — v0.4.1

The following are selected redacted captures from the actual lab, not recreated screenshots. The full [27-image evidence journal](screenshots/README.md#milestone-v041--22-27-december-2026) covers setup, troubleshooting, enrolment, historical query tests and alert creation.

### Identity and endpoint validation

![03 gpo audit success](screenshots/v04-active-directory-03-gpo-audit-success.png)

Group Membership audit policy applied successfully; earlier unsuccessful checks and NTP verification are retained in the evidence journal.

### SIEM enrolment

![04 agent active](screenshots/v04-wazuh-04-agent-active.png)

One active Windows agent; WS01 agent enrolment remains pending.

### Detection validation

![02 soc 001 medium alert](screenshots/v04-detections-02-soc-001-medium-alert.png)

SOC-001 — medium-severity alert after six matching historical failed-logon findings.

![07 soc 002 high alert](screenshots/v04-detections-07-soc-002-high-alert.png)

SOC-002 — high-severity correlation alert after six failure and two success findings.

![10 soc 003 medium alert](screenshots/v04-detections-10-soc-003-medium-alert.png)

SOC-003 — medium-severity alert on one Sysmon process creation record matching the encoded-command filter.

These are historical laboratory replay results, not proof of live monitoring efficacy or compromise. See [detection logic and limitations](docs/09-wazuh-detection-engineering.md).

## Repository guide

- [Architecture and addressing](architecture/ip-addressing.md)
- [Troubleshooting journal](docs/troubleshooting.md)
- [Change history](CHANGELOG.md)
- [Evidence index](screenshots/README.md)

## Publication and security

Only selected, sanitised lab evidence is included. No passwords, configuration XML backups, agent keys or public IPs are intended for publication. Private virtual lab addressing is retained for reproducibility. All practical security testing is restricted to my authorised lab. This is a learning project, not a production implementation.

[My cybersecurity portfolio](https://ridwan-oseni.github.io/PORTFOLIO/)

