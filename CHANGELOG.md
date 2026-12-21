# Change history

## 2026-12-21 — Firewall baseline (v0.2)
- Restricted management LAN with explicit admin HTTPS access; disabled broad default IPv4/IPv6 pass rules.
- Confirmed successful TCP/443 retest and fresh browser login.
- Reviewed the supplied empty WAN rules list; full rule/NAT exposure review remains pending.
- Saved private firewall configuration backup (user-confirmed).
- Prepared Windows Server deployment; inter-zone and unauthorised access tests remain pending.

## 2026-12-20 — Initial repository snapshot (v0.1)
- Recorded VMware networking, FW01 installation, management ICMP/TCP tests, network interfaces and addressing.
- Documented workstation DHCP and migration selection to Kea.
- Captured IP and port aliases plus initial WORKSTATIONS, SERVERS and SOC policy configuration.
- Recorded troubleshooting, pending validations and deployment roadmap.
- Management LAN hardening and WAN review remain incomplete.

This is a retrospective snapshot, not a claim that historical Git commits were made on each milestone date. Future changes can be recorded as the lab progresses.
