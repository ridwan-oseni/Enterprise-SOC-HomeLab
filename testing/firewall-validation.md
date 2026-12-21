# Firewall validation plan

The management HTTPS retest has passed; all other entries below remain **NOT RUN**. Run tests after VM deployment on the correct network; record timestamp, source, destination, expected/actual result, rule hit and evidence. Use approved lab hosts only.

| Source | Destination / service | Expected outcome | Status |
|---|---|---|---|
| Workstation VM | DHCP lease on VMnet4 | Lease 10.10.30.100–200 and correct options | Not run |
| Workstation VM | 10.10.30.1 TCP/UDP 53 | Allow if resolver listening | Not run |
| Workstation VM | DC01 TCP/UDP AD services | Allow only configured services, after DC deployment | Not run |
| Workstation VM | Management GUI TCP/443 | Block and log | Not run |
| Workstation VM | WAZUH01 agent ports | Block initially; allow only confirmed version when enabled | Not run |
| Workstation VM | external HTTPS | Allow if DNS and NAT function | Not run |
| Server VM | other private network initiations without exception | Block and log | Not run |
| Server VM | 10.10.20.1 DNS; external HTTPS | Allow if services/NAT function | Not run |
| SOC VM | 10.10.40.1 UDP/123 | Allow if NTP listening | Not run |
| SOC VM | unauthorized routed private destination | Block and log | Not run |
| Admin host | FW01 TCP/443 after hardening | Allow; verify fresh connection before disabling safeguards | Passed: TCP/443 and fresh login (21 Dec); rule match not independently confirmed |
| Non-admin management client | FW01 TCP/443 after hardening | Block; verify anti-lockout/default rules no longer bypass restriction | Not run |

Check firewall logs, state table and service availability to distinguish a policy block from an absent service or OS firewall. Document IPv6 policy separately before calling the lab isolated.

## Result record template

| Date/time | Test | Expected | Actual | Pass/fail | Evidence | Follow-up |
|---|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | Not run | TBD | TBD |
