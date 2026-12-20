# 06 — Roadmap and next steps

## Immediate: finish perimeter and management configuration

- [ ] Add explicit ADMIN_HOST → LAN address TCP/443 and verify fresh management session.
- [ ] Review all LAN rules; retain anti-lockout until a tested replacement and console recovery are available.
- [ ] Confirm required administrative access to DC01 and WAZUH01, with narrowly scoped ports.
- [ ] Review WAN reserved-network settings for VMware private NAT and verify no incoming management exposure.
- [ ] Check DNS Resolver, NTP, outbound NAT, IPv6 and state handling.
- [ ] Save a new private configuration backup; never commit config.xml.
- [ ] Capture post-correction WORKSTATIONS screenshot and confirm SOC web rule description.

## Later milestones

| Stage | Planned deliverables |
|---|---|
| Windows Server | DC01 static addressing, AD DS, DNS, Group Policy; confirm AD domain naming |
| Windows workstation | DHCP lease, domain join, policy application, endpoint logging |
| Wazuh | WAZUH01 deployment; verify version/resource requirements; enable only required agent ports |
| Monitoring | Agent enrolment and log ingestion, firewall logging, timestamp correlation |
| Investigations | Authorised test events; alert triage, evidence, severity, response, lessons learned |
| Final validation | Complete traffic matrix, remediation, security review, updated documentation |

Each stage will contain implementation evidence, troubleshooting and dated test results. No planned outcome is reported as complete.
