# Network addressing and interface mapping

Each VMware virtual network is a separate Layer 2 segment, not an 802.1Q VLAN. pfSense routes between the segments using distinct virtual NICs.

| Zone | VMware switch | NIC | Subnet | Firewall address | Host / assignment |
|---|---|---|---|---|---|
| WAN | VMnet8 (NAT) | em0 | 192.168.125.0/24 | 192.168.125.128 observed DHCP lease | Upstream VMware NAT |
| Management (LAN) | VMnet2 | em1 | 10.10.10.0/24 | 10.10.10.1 | Windows host 10.10.10.10 static |
| SERVERS | VMnet3 | em2 | 10.10.20.0/24 | 10.10.20.1 | DC01 10.10.20.10 planned |
| WORKSTATIONS | VMnet4 | em3 | 10.10.30.0/24 | 10.10.30.1 | DHCP 10.10.30.100–200 |
| SOC | VMnet5 | em4 | 10.10.40.0/24 | 10.10.40.1 | WAZUH01 10.10.40.10 planned |

All listed internal networks use /24 (255.255.255.0). WAN address is a lease, not a reservation. The firewall is named FW01 and its configured domain is cyberlab.test. The Active Directory domain name is not yet deployed; final naming will be confirmed before promotion.

![Current logical topology](network-topology.png)

The host adapter is retained on the management network only; VMware DHCP is disabled on the custom internal networks. pfSense supplies workstation DHCP. VMware NAT/DHCP on the WAN remains separate from the workstation scope.

