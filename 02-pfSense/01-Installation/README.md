# 02 — pfSense installation and management access

## Objective
Deploy FW01 as the central gateway and confirm access from the Windows management host.

## Implementation
- Boot the standard Netgate installer from the VM.
- Assign WAN to em0 (VMware NAT, DHCP) and LAN to em1 (static 10.10.10.1/24).
- Select CE, with UFS/GPT and a 20 GB virtual disk, after installer/media and disk issues were resolved.
- Complete installation and reboot. Console reported pfSense CE 2.9.2-RELEASE.
- From Windows, verify LAN reachability and TCP/443, then open the local web configurator using HTTPS.
- Complete the initial setup wizard. Set hostname FW01 and firewall domain cyberlab.test. The user subsequently confirmed general settings and saved a configuration backup. Final time zone and password-change evidence are not independently recorded here.

![WAN DHCP configuration](01-wan-dhcp.png)

![Initial interface confirmation](02-interface-confirmation.png)

![Boot completion; device identifier masked](04-boot-console-redacted.png)

## Verification
Initial management ping and TCP/443 passed; see [test results](connectivity-tests.md). This is not a test of internet access, TLS trust or inter-zone policies.

## Lessons learned
Installer media selection, virtual disk integrity and console-job control mattered. See [troubleshooting](../../TROUBLESHOOTING.md).

Reference: [Netgate install walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html).

## Troubleshooting during deployment
- Beta-only installer selection: replaced media with standard installer and selected CE.
- Ctrl+Z suspended the installer; resumed with `fg` and continued.
- Virtual disk write failure/corruption: relocated the VM outside a synced folder, replaced its disk and restarted the installation. Sync interference is suspected, not proven.
- Result: console booted successfully and management TCP/443 and ICMP passed. See [transcribed tests](connectivity-tests.md).

![Suspended installer before recovery](03-suspended-installer.png)

*Intermediate failure; not the final installation state.*
