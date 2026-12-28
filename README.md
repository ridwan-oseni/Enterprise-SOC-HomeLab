# Enterprise SOC HomeLab

**Ridwan Oseni | Cybersecurity · Network Security · Security Operations**

Virtual enterprise-style SOC lab with pfSense, network segmentation, Windows Server Active Directory, Wazuh 5.0.0 and Sysmon. The repository is a chronological implementation journal: every activity has its procedure, rationale, observations, issues, lessons and original public evidence together.

![Logical network topology](01-Lab-Planning/network-topology.png)

## Implementation journey

| Stage | Milestone | Status |
|---|---|---|
| [01 — Lab planning](01-Lab-Planning/) | VMware architecture and sizing | Configured |
| [02 — pfSense](02-pfSense/) | Installation, segmentation, DHCP, firewall policies, management hardening | Baseline configured; partial validation |
| [03 — Active Directory](03-Active-Directory/) | DC01 deployment, DNS, OU design, auditing, NTP and WS01 domain join | Key validations passed |
| [04 — Wazuh](04-Wazuh/) | SIEM deployment, agent onboarding, normalized telemetry and detections | DC01 active; 3 historical replay alerts |

## Detection engineering

| Use case | Result | Severity |
|---|---|---|
| [SOC-001 — Repeated authentication failures](04-Wazuh/03-Detection-Engineering/SOC-001-Repeated-Authentication-Failures/) | 6 matching 4625 findings, 1 alert | Medium |
| [SOC-002 — Successful login after failures](04-Wazuh/03-Detection-Engineering/SOC-002-Successful-Login-After-Failures/) | 6 failure + 2 success findings, 1 alert | High |
| [SOC-003 — Encoded PowerShell](04-Wazuh/03-Detection-Engineering/SOC-003-Encoded-PowerShell/) | 1 Sysmon Event 1 record, 1 alert | Medium |

Each folder includes independent replay/live query and trigger files, screenshots and investigation notes. Historical replay validation is not live detection validation; fresh positive/negative controls are pending. Findings may duplicate underlying events. SOC-004 is planned, not complete.

## Repository guide
- [Roadmap and outstanding validation](ROADMAP.md)
- [Troubleshooting index](TROUBLESHOOTING.md)
- [Change history](CHANGELOG.md)
- [Documentation standard](DOCUMENTATION-STANDARD.md)

## Security and privacy
Authorised, isolated lab only. All screenshots are existing public lab evidence; previously redacted versions are reused unchanged. Earlier lab-private addressing is retained for reproducibility. No real credentials, agent keys, enrolment tokens or private configuration exports. The project is educational, not a production design.

[My cybersecurity portfolio](https://ridwan-oseni.github.io/PORTFOLIO/)
