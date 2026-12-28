# Initial management connectivity testing

Source: Windows management adapter VMware VMnet2, 10.10.10.10. Destination: pfSense LAN 10.10.10.1.

The following results were transcribed from the screenshots shared during the project. The original ping and port-test image files were not available in the selected evidence set, so this is a faithful text summary, not a recreated screenshot.

## ICMP reachability

```powershell
ping 10.10.10.1
```

| Metric | Observed result |
|---|---|
| Packets sent / received / lost | 4 / 4 / 0 |
| Loss | 0% |
| Round-trip min / max / average | 1 / 2 / 1 ms |
| Reply TTL | 64 |

**Result: PASS** — basic management reachability.

## HTTPS TCP connection

```powershell
Test-NetConnection 10.10.10.1 -Port 443
```

| Field | Observed result |
|---|---|
| RemoteAddress | 10.10.10.1 |
| RemotePort | 443 |
| SourceAddress | 10.10.10.10 |
| InterfaceAlias | VMware Network Adapter VMnet2 |
| TcpTestSucceeded | True |

**Result: PASS** — TCP connection established to the management port; web setup wizard subsequently reached. This does not establish TLS certificate trust or general network isolation.
