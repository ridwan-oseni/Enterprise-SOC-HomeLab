# 01 — Lab planning and VMware networking

## Objective
Create a resource-conscious enterprise-style virtual security lab, with traffic routed through a central firewall rather than placing all VMs on one shared network.

## Host and VM specifications

| Resource | Recorded configuration |
|---|---|
| Host | HP EliteBook x360 1030 G2 |
| CPU | Intel Core i7-7600U |
| RAM | 16 GB |
| Free disk space before build | 377.66 GB |
| Hypervisor | VMware Workstation |
| FW01 initial VM | 1 vCPU, 2 GB RAM, 20 GB virtual disk, five virtual NICs |

The host's memory capacity is a constraint. Later services should be deployed and tested in stages; avoid assuming every VM can run concurrently.

## Implementation
1. Open VMware Virtual Network Editor and preserve the NAT configuration on VMnet8.
2. Create VMnet2–5 with the separate private subnets in the [addressing plan](ip-addressing.md).
3. Retain the Windows host adapter for VMnet2; remove direct host connectivity and disable VMware DHCP on the other custom internal switches.
4. Configure the Windows management adapter to 10.10.10.10/24; no default gateway is intended on that adapter.
5. Create the firewall VM and map its adapters to the five virtual switches.

![Virtual network editor](02-vmware-network-editor.png)

![Host management IPv4 configuration](01-management-host-ip.png)

## Security rationale
Separate broadcast domains make it possible to enforce a routed boundary. Firewall rules alone cannot control traffic between devices on the same Layer 2 segment; endpoint firewall and host hardening remain necessary.

## Validation
VMware configuration and management IP were visually confirmed. Inter-zone isolation testing comes later.

## Lessons learned
Plan resource allocation before deploying workloads. Single-host constraints require staged testing; a segmented virtual network is not proof of enforcement.

![Logical topology](network-topology.png)
