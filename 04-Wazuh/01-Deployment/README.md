# 01 — Wazuh deployment and service health

**Milestone:** 24–27 December 2026 | Ubuntu Server in SOC zone

## Objective
Deploy a dedicated SIEM server and confirm service and dashboard availability before enrolling agents.

## Implementation
- Create Ubuntu Server WAZUH01 VM in the SOC network.
- Install Wazuh 5.0.0 manager, indexer and dashboard; restart services after configuration.
- Scope dashboard access using pfSense; verify service state and dashboard access before onboarding.
- The retained screenshot shows installation components active; it is not a full installation command transcript.

![Manager, indexer and dashboard active](01-services-active.png)

*Manager, indexer and dashboard active.*
![Dashboard accessible before enrolment; no agents expected](02-dashboard-before-enrolment.png)

*Dashboard accessible before enrolment; no agents expected.*
## Troubleshooting
Initial dashboard access/connectivity failed; access was restored after firewall configuration and a later pfSense restart. WAZUH01 reported repeated e1000 virtual adapter transmit hangs; host RAM usage reached 94%. These are separate observed symptoms; neither establishes the root cause of the connectivity outage. 
![Repeated e1000 virtual NIC transmit-hang diagnostics](01-e1000-transmit-hang.png)

*Repeated e1000 virtual NIC transmit-hang diagnostics.*
![Host 16 GB RAM at 94% utilisation](02-host-memory-pressure.png)

*Host 16 GB RAM at 94% utilisation.*
## Lessons and follow-up
Verify service health, network rules and packet flow separately; avoid broadly relaxing firewall rules. Stage workloads to fit host capacity. Root cause of NIC hang is unresolved; monitor recurrence and verify resource/driver configuration.
