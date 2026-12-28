# 03 — WS01 domain join and validation

**Milestone:** before Wazuh onboarding, 22–24 December 2026.

## Objective
Join one Windows client to the isolated AD domain and confirm that identity and network dependencies are functional.

## Implementation
- Deploy Windows workstation with VMware Tools on the workstation network.
- Set the domain controller as DNS server; verify name resolution, AD SRV discovery and relevant TCP ports before joining.
- Join the domain, restart and verify membership, secure channel and standard domain-user sign-in.
- Domain user sign-in and secure channel were verified in the implementation record; the preserved screenshot specifically verifies domain membership.

## Evidence
![DNS lookup, AD service discovery and successful port connectivity](01-dns-and-ad-port-tests.png)

*DNS lookup, AD service discovery and successful port connectivity.*
![Workstation PartOfDomain = True](02-domain-join.png)

*Workstation PartOfDomain = True.*
## Troubleshooting and lessons
Domain join depends on AD DNS, reachable services and accurate time. DNS/port validation preceded successful membership. VMware copy/paste was also problematic during setup; VMware Tools and settings were checked. No unsupported claim of all firewall tests or endpoint security coverage is made.
