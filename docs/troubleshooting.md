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
