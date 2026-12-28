# 03 — Network segmentation

## Implementation
With WAN and LAN working, use Interfaces → Assignments to add em2, em3 and em4. Configure each as enabled, static IPv4 /24, IPv6 configuration type None, upstream gateway None, and leave internal private-network and bogon interface flags unchecked. Save and apply.

| Interface | Gateway | Purpose |
|---|---|---|
| SERVERS | 10.10.20.1 | Planned domain controller / server workloads |
| WORKSTATIONS | 10.10.30.1 | Client endpoints |
| SOC | 10.10.40.1 | Planned SIEM and monitoring |

![Workstations static IPv4](03-workstations-ipv4.png)

![SOC static IPv4](05-soc-ipv4.png)

![Console interface summary](06-console-interface-summary.png)

## Security rationale
The separate interfaces define routing boundaries. Traffic initiated from a segment is evaluated against the ingress interface rules. Specific allows are introduced before broad blocks, with default denial for unmatched traffic.

## Validation
Interface IPs and assignments were recorded in the console. Routing and firewall enforcement remain untested from client VMs. IPv6 is not part of this design; verify no unintended IPv6 routing before declaring isolation complete.

Reference: [pfSense rule methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html).

## Additional evidence and lesson
![SOC interface assignment](04-soc-interface.png)

Check interface assignments and address masks separately from firewall policy; a configured interface does not prove traffic can traverse it.
