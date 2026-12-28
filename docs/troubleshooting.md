# Troubleshooting journal

| ID | Symptom | Action and result | Evidence/status |
|---|---|---|---|
| INC-001 | Installer presented beta-only software selection | Replaced beta media with standard installer and selected CE | Recovered; prior implementation record |
| INC-002 | Ctrl+Z suspended the installer | Used fg to resume the suspended job | Recovered; screenshot below |
| INC-003 | VMware virtual disk write failure and subsequent corruption | Relocated VM outside a synced directory, replaced virtual disk, restarted installation | Recovered; sync interference suspected, not proven |
| INC-004 | WORKSTATIONS AD TCP rule initially used SERVERS subnets as source | Corrected source to WORKSTATIONS subnets | Confirmed in rules screenshot |
| INC-005 | Web rule did not display destination inversion | Unchecked source inversion; checked destination inversion for PRIVATE_NETWORKS | User confirmed fix; final screenshot and live validation pending |
| INC-006 | ISC DHCP warning | Selected Kea backend and confirmed DHCP settings | Lease validation pending |

![Suspended installer](../screenshots/installation/03-suspended-installer.png)

![INC-005 before correction: incorrect source inversion, destination not inverted](../screenshots/firewall/05-source-inversion-error-before-fix.png)

## Lessons
Check rule order, source interface, address inversion and port alias carefully. Record the initial symptom, actual corrective action and observed result without claiming success where a subsequent test is still required.


## Later troubleshooting (22–27 December 2026)

- **Audit policy:** computer policy refresh succeeded but several audited subcategories remained at No Auditing. A later GPO-only Group Membership test reported Success. Root cause of earlier settings remains unconfirmed. [00-gpo-audit-before-fix](../screenshots/v04-active-directory-00-gpo-audit-before-fix.png) · [03-gpo-audit-success](../screenshots/v04-active-directory-03-gpo-audit-success.png)
- **Time and domain connectivity:** Windows time samples and DNS/AD port tests returned successfully; WS01 later reported domain membership. [02-ntp-sync](../screenshots/v04-active-directory-02-ntp-sync.png) · [01-dns-and-ad-port-tests](../screenshots/v04-endpoint-01-dns-and-ad-port-tests.png) · [02-domain-join](../screenshots/v04-endpoint-02-domain-join.png)
- **Resource and networking constraints:** 94% RAM usage on the host; WAZUH01 printed repeated e1000 transmit-hang diagnostics. Access was restored after restarting pfSense as previously recorded; adapter/driver and resource causes remain unconfirmed. [02-host-memory-pressure](../screenshots/v04-troubleshooting-02-host-memory-pressure.png) · [01-e1000-transmit-hang](../screenshots/v04-troubleshooting-01-e1000-transmit-hang.png)
- **Detection query time window:** initial five-minute rolling query returned no data; fixed historical window retrieved six findings. Replay is not a live test. [01a-soc-001-empty-rolling-window](../screenshots/v04-detections-01a-soc-001-empty-rolling-window.png) · [01-soc-001-query-six-findings](../screenshots/v04-detections-01-soc-001-query-six-findings.png)
- **Findings versus events:** PowerShell search on findings returned no match; normalized Sysmon event query returned one matching record. [08-soc-003-findings-no-match](../screenshots/v04-detections-08-soc-003-findings-no-match.png) · [09-soc-003-normalized-event-query](../screenshots/v04-detections-09-soc-003-normalized-event-query.png)

