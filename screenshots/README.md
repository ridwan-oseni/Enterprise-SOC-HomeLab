# Evidence index

Images are selected actual project screenshots with descriptive filenames. The console evidence has identifying details masked or cropped. Other images retain the isolated lab's private addressing. No raw configuration backups are included. Review any future media before publishing.

- [Installation evidence](installation/) — installer selections and boot completion.
- [Network evidence](network/) — VMware networking, management address, interface configs and console.
- [DHCP evidence](dhcp/) — pool, DNS, gateway and Kea selection.
- [Firewall evidence](firewall/) — aliases, work-in-progress screenshots, troubleshooting and applied server/SOC rules.

The screenshot labelled source-inversion-error-before-fix intentionally records an incorrect intermediate configuration. It must not be copied as the final rule. The final WORKSTATIONS correction is user-confirmed, pending screenshot and live verification. The SOC web description was missing at capture time. Ping and HTTPS port-test output is transcribed in [connectivity tests](../testing/connectivity-tests.md).

## Baseline evidence (21 December 2026)

- [08-lan-default-rules-disabled.png](firewall/08-lan-default-rules-disabled.png) — LAN policy: explicit HTTPS rule active; broad IPv4 and IPv6 rules disabled. Anti-lockout remains visible in this capture.
- [09-admin-https-retest.png](firewall/09-admin-https-retest.png) — PowerShell TCP/443 retest from ADMIN_HOST; TcpTestSucceeded: True. A fresh browser login also succeeded, as reported.
- [10-wan-empty-rule-list.png](firewall/10-wan-empty-rule-list.png) — Empty interface rule list supplied during WAN review; tab name is outside the crop.


## Milestone v0.4.1 — 22–27 December 2026

Evidence published 28 December 2026. The 27 actual screenshots below extend the initial firewall baseline through AD, endpoint setup, Wazuh onboarding and SOC-001–003. Opaque raster masks or crops remove selected addresses, domain/account values, unique IDs and other identifiers. Generic synthetic lab host labels, event codes, dates, counts and diagnostic details are retained where useful. Original screenshots and private configuration backups remain private. Earlier screenshots are not re-sanitised by this update.

### Active directory

| Screenshot | What it demonstrates |
|---|---|
| [00-gpo-audit-before-fix](v04-active-directory-00-gpo-audit-before-fix.png) | Initial audit check: policy refresh succeeds, but three subcategories still show No Auditing. |
| [01-ou-structure](v04-active-directory-01-ou-structure.png) | AD organisational units and group structure. |
| [02-ntp-sync](v04-active-directory-02-ntp-sync.png) | Windows time service reconfigured and verification samples returned. |
| [03-gpo-audit-success](v04-active-directory-03-gpo-audit-success.png) | GPO-only Group Membership auditing reports Success after refresh. |

### Endpoint

| Screenshot | What it demonstrates |
|---|---|
| [01-dns-and-ad-port-tests](v04-endpoint-01-dns-and-ad-port-tests.png) | DNS resolution, AD service discovery and successful TCP connectivity tests. |
| [02-domain-join](v04-endpoint-02-domain-join.png) | Windows workstation reports PartOfDomain = True. |

### Firewall

| Screenshot | What it demonstrates |
|---|---|
| [11-dc01-wazuh-restricted-rule](v04-firewall-11-dc01-wazuh-restricted-rule.png) | Restricted TCP/1517 rule and older disabled Wazuh rules; configuration evidence. |

### Wazuh

| Screenshot | What it demonstrates |
|---|---|
| [01-services-active](v04-wazuh-01-services-active.png) | Manager, indexer and dashboard systemd services report active. |
| [02-dashboard-before-enrolment](v04-wazuh-02-dashboard-before-enrolment.png) | Dashboard accessible before agent enrolment; zero agents is expected at this stage. |
| [03-agent-port-test](v04-wazuh-03-agent-port-test.png) | Agent TCP/1517 connection succeeds. |
| [04-agent-active](v04-wazuh-04-agent-active.png) | Dashboard reports one active Windows agent. |
| [05-normalized-agent-metadata](v04-wazuh-05-normalized-agent-metadata.png) | Normalized Windows agent telemetry, with identifiers obscured. |

### Troubleshooting

| Screenshot | What it demonstrates |
|---|---|
| [01-e1000-transmit-hang](v04-troubleshooting-01-e1000-transmit-hang.png) | Repeated virtual NIC transmit-hang kernel diagnostics; root cause not established. |
| [02-host-memory-pressure](v04-troubleshooting-02-host-memory-pressure.png) | Host memory at 94% utilisation, evidence of constrained capacity, not proof of root cause. |

### Detections

| Screenshot | What it demonstrates |
|---|---|
| [00-windows-4625-finding](v04-detections-00-windows-4625-finding.png) | Windows 4625 authentication failure and bad-password status. |
| [01a-soc-001-empty-rolling-window](v04-detections-01a-soc-001-empty-rolling-window.png) | Initial rolling-window extraction returns zero matches. |
| [01-soc-001-query-six-findings](v04-detections-01-soc-001-query-six-findings.png) | Fixed historical extraction returns six matching findings in one host/account bucket. |
| [01b-soc-001-trigger-config](v04-detections-01b-soc-001-trigger-config.png) | Per-bucket trigger threshold >=5 and medium severity, before preview. |
| [02-soc-001-medium-alert](v04-detections-02-soc-001-medium-alert.png) | One active medium-severity SOC-001 alert, zero errors. |
| [03-soc-002-event-timeline](v04-detections-03-soc-002-event-timeline.png) | Chronological 4625 failures followed by 4624 successes. |
| [04-soc-002-failure-aggregation](v04-detections-04-soc-002-failure-aggregation.png) | Eight total findings, six failures, with latest failure time. |
| [05-soc-002-success-aggregation](v04-detections-05-soc-002-success-aggregation.png) | Two success findings and latest success time. |
| [06-soc-002-trigger-preview](v04-detections-06-soc-002-trigger-preview.png) | High-severity correlation trigger returns the qualifying bucket. |
| [07-soc-002-high-alert](v04-detections-07-soc-002-high-alert.png) | SOC-002 high-severity alert generated. |
| [08-soc-003-findings-no-match](v04-detections-08-soc-003-findings-no-match.png) | Initial Findings search has no match; this motivated searching normalized events. |
| [09-soc-003-normalized-event-query](v04-detections-09-soc-003-normalized-event-query.png) | Sysmon event 1 query matches one record; exact encoded-command argument filter visible. |
| [10-soc-003-medium-alert](v04-detections-10-soc-003-medium-alert.png) | SOC-003 medium-severity query monitor alert generated. |


