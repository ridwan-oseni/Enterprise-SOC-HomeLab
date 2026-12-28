# 07 — Firewall baseline and management hardening

**Date:** 21 December 2026

## Scope

The firewall foundation is configured for the management, server, workstation and SOC networks. The first baseline configuration backup has been saved privately (user-confirmed). This is a configuration milestone, not a claim of fully validated isolation.

## Management changes

- Active: ADMIN_HOST (10.10.10.10) → LAN address (10.10.10.1), TCP/443; logging enabled.
- Disabled: broad default LAN IPv4 and IPv6 pass rules and the optional DC01 RDP rule.
- Keep future management and monitoring exceptions disabled or absent until a service requires them.
- Anti-lockout removal is not independently evidenced: the earlier rules screenshot still shows it. Confirm its absence and test access from a non-admin client before claiming exclusive admin-host access.

![LAN policy: explicit HTTPS rule active; broad IPv4 and IPv6 rules disabled. Anti-lockout remains visible in this capture.](08-lan-default-rules-disabled.png)

LAN policy: explicit HTTPS rule active; broad IPv4 and IPv6 rules disabled. Anti-lockout remains visible in this capture.

![PowerShell TCP/443 retest from ADMIN_HOST; TcpTestSucceeded: True. A fresh browser login also succeeded, as reported.](09-admin-https-retest.png)

PowerShell TCP/443 retest from ADMIN_HOST; TcpTestSucceeded: True. A fresh browser login also succeeded, as reported.

## WAN and recovery

No user rules were visible in the supplied interface screenshot during WAN review. Verify the WAN tab, floating rules, NAT/port forwards and upstream VMware NAT exposure before asserting that no inbound path exists.

![Empty interface rule list supplied during WAN review; tab name is outside the crop.](10-wan-empty-rule-list.png)

Empty interface rule list supplied during WAN review; tab name is outside the crop.

The configuration export is private. Its contents, encryption and restore operation have not been independently verified. No XML backup belongs in this public repository.

## Next milestone

Deploy Windows Server DC01 on VMnet3 at 10.10.20.10/24. Validate local DNS, external connectivity and actual firewall rule hits before AD promotion, then perform domain-join and denied-flow tests. Wazuh exceptions will be enabled only for the deployed version.

Reference: [Netgate rule methodology and anti-lockout](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html).

## Lessons learned
Validate the narrow management path before disabling broad rules, keep console recovery and private backups, and test denial from a non-admin source. The anti-lockout and WAN/NAT exposure checks remain open.
