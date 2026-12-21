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
