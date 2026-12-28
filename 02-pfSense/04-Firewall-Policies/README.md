# 05 — Firewall security policies

## Objective
Implement least-privilege routed IPv4 policies by allowing specific necessary services before blocking other RFC1918 destinations. Permit restricted outbound web traffic, not unrestricted internet protocols.

## IP aliases

| Alias | Value |
|---|---|
| ADMIN_HOST | 10.10.10.10 |
| DOMAIN_CONTROLLER | 10.10.20.10 (planned) |
| WAZUH_SERVER | 10.10.40.10 (planned) |
| PRIVATE_NETWORKS | 10.0.0.0/8; 172.16.0.0/12; 192.168.0.0/16 |

![Configured IP aliases](01-ip-aliases.png)

## Port aliases

| Alias | Configured value |
|---|---|
| AD_TCP_PORTS | 53, 88, 135, 389, 445, 464, 3268, 49152:65535 |
| AD_UDP_PORTS | 53, 88, 123, 389, 464 |
| WAZUH_V4_PORTS | 1514, 1515 |
| WAZUH_V5_PORTS | 1517 (placeholder, version-specific requirements unverified) |
| WEB_PORTS | 80, 443 |

![Configured port aliases](02-port-aliases.png)

The Wazuh aliases are recorded as configured, not guaranteed version requirements. Keep their pass rules disabled until the deployed version and official port documentation are confirmed. AD service coverage will be checked against the actual deployment.

## WORKSTATIONS policy

Source is WORKSTATIONS subnets, source ports any. IPv4 rules ordered top to bottom.

| # | Action | Protocol | Destination | Ports | Description | Log |
|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | WORKSTATIONS address | 53 | ALLOW_WORKSTATIONS_DNS | Yes |
| 2 | Pass | TCP | DOMAIN_CONTROLLER | AD_TCP_PORTS | ALLOW_WORKSTATIONS_AD_TCP | Yes |
| 3 | Pass | UDP | DOMAIN_CONTROLLER | AD_UDP_PORTS | ALLOW_WORKSTATIONS_AD_UDP | Yes |
| 4 | Disabled | TCP | WAZUH_SERVER | WAZUH_V4_PORTS | ALLOW_WORKSTATIONS_WAZUH_V4 | Yes |
| 5 | Disabled | TCP | WAZUH_SERVER | WAZUH_V5_PORTS | ALLOW_WORKSTATIONS_WAZUH_V5 | Yes |
| 6 | Block | Any | PRIVATE_NETWORKS | Any | BLOCK_WORKSTATIONS_PRIVATE_NETWORKS | Yes |
| 7 | Pass | TCP | ! PRIVATE_NETWORKS | WEB_PORTS | ALLOW_WORKSTATIONS_WEB | No |

![First five rules before final block and web rules](04-workstations-first-five-rules.png)

The web rule initially inverted the source rather than destination. The user confirmed the correction; a post-correction WORKSTATIONS screenshot and traffic test remain outstanding. See [troubleshooting](../../TROUBLESHOOTING.md).

## SERVERS policy

Source is SERVERS subnets; source ports any.

| # | Action | Protocol | Destination | Ports | Description |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | SERVERS address | 53 | ALLOW_SERVERS_DNS |
| 2 | Disabled | TCP | WAZUH_SERVER | WAZUH_V4_PORTS | ALLOW_SERVERS_WAZUH_V4 |
| 3 | Disabled | TCP | WAZUH_SERVER | WAZUH_V5_PORTS | ALLOW_SERVERS_WAZUH_V5 |
| 4 | Block | Any | PRIVATE_NETWORKS | Any | BLOCK_SERVERS_PRIVATE_NETWORKS |
| 5 | Pass | TCP | ! PRIVATE_NETWORKS | WEB_PORTS | ALLOW_SERVERS_WEB |

![Applied SERVERS policy](06-servers-rules.png)

## SOC policy

Source is SOC subnets; source ports any.

| # | Action | Protocol | Destination | Ports | Description |
|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | SOC address | 53 | ALLOW_SOC_DNS |
| 2 | Pass | UDP | SOC address | 123 | ALLOW_SOC_NTP |
| 3 | Block | Any | PRIVATE_NETWORKS | Any | BLOCK_SOC_PRIVATE_NETWORKS |
| 4 | Pass | TCP | ! PRIVATE_NETWORKS | WEB_PORTS | ALLOW_SOC_WEB (description requested; screenshot still blank) |

![SOC policy; web-rule description pending in screenshot](07-soc-rules.png)

## Design rationale and limitations

- Interface rules operate on inbound traffic; pfSense permits return traffic for established stateful connections.
- Logging is enabled for explicit private-network blocks and selected service rules; routine web traffic is not logged by these rules.
- Inverted destination means outside the configured RFC1918 ranges, **not necessarily globally routable or trustworthy**. No content filtering is asserted.
- Explicit block is for visibility and ordering; unmatched traffic is otherwise denied by default, subject to other rule classes/automatic rules. Same-subnet traffic is not filtered by these routed policies.
- DNS Resolver and NTP must actually listen on the intended interfaces. Verify these services, automatic outbound NAT, IPv6 handling and floating rules during testing.
- The initial policy is designed to limit unnecessary inter-zone initiation. Wazuh monitoring, AD, and all negative tests remain pending.

References: [Firewall fundamentals](https://docs.netgate.com/pfsense/en/latest/firewall/fundamentals.html), [rule methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html), [DNS resolver](https://docs.netgate.com/pfsense/en/latest/services/dns/resolver-config.html), [NTP configuration](https://docs.netgate.com/pfsense/en/latest/services/ntpd/server.html).

## Troubleshooting and remediation
The AD TCP rule initially used SERVERS subnets as source; corrected to WORKSTATIONS subnets. The web rule initially inverted the source rather than destination. Corrected the inversion as reported; final screenshot and denied-flow tests remain pending.

![Workstation DNS configuration](03-workstations-dns.png)

![Incorrect inversion before correction](05-source-inversion-error-before-fix.png)

*Intermediate incorrect rule, retained as troubleshooting evidence.*

## Follow-up
Use the [validation matrix](validation-plan.md) to record allowed and blocked flows, rule hits and state table evidence. Do not claim isolation based only on configuration.
