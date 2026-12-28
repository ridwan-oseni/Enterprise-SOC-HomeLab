# 04 — Workstation DHCP

## Objective
Provide dynamic IPv4 settings to client VMs without a competing VMware DHCP service.

| Parameter | Configured / intended value |
|---|---|
| Interface | WORKSTATIONS |
| DHCP pool | 10.10.30.100–10.10.30.200 (101 addresses) |
| Subnet | 10.10.30.0/24 |
| Default gateway | 10.10.30.1 |
| Current DNS | 10.10.30.1 |
| Domain suffix | cyberlab.test |
| Backend | Kea selected; user confirmed DHCP settings |

The original scope was configured on ISC DHCP. The interface warned that ISC DHCP was deprecated; Kea was selected under System → Advanced → Networking.

![Address pool and DNS](01-address-pool.png)

![Gateway and domain](02-gateway-domain.png)

![Kea selected](03-kea-selection.png)

## Pending validation
Connect a workstation to VMnet4 only, renew its lease, confirm address, mask, gateway and DNS, then verify the active backend and lease under the DHCP status pages. After AD deployment, change domain-member DNS to the domain controller and validate AD DNS/SRV records.

Do not treat a DHCP configuration screenshot as evidence that a client has obtained a valid lease.

## Troubleshooting and lessons
The ISC deprecation warning prompted switching to Kea. The settings were confirmed after the change; a workstation lease validation is still pending. DHCP success depends on the actual client configuration, not the scope alone.
