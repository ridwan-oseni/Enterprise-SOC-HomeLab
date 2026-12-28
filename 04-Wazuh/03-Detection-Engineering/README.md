# 03 — Detection engineering

## Objective
Build analyst-friendly monitors, test controlled behaviour, and document query logic, evidence and limitations.

## Detection catalogue

| Use case | Input | Logic | Severity | Historical result | ATT&CK mapping |
|---|---|---|---|---|---|
| SOC-001 | Windows 4625 findings | >=5 failed logon records per host/account within 5 min | 3 Medium | 6 records, 1 alert | T1110 Brute Force |
| SOC-002 | Windows 4625 + 4624 findings | >=5 failures and >=1 success per host/domain/account; latest success after latest failure, within 10 min | 2 High | 6 failure + 2 success records, 1 alert | T1110, T1078 Valid Accounts |
| SOC-003 | Sysmon 1 normalized events | PowerShell executable with exact -EncodedCommand argument, within 10 min | 3 Medium | 1 event, 1 alert | T1059.001 PowerShell |

All three monitors were scheduled every minute, tested with fixed historical UTC range queries and produced dashboard alerts on 27 December. The intended rolling windows below still require confirmation in the saved monitors and fresh positive/negative tests. Notifications are not configured. Mappings describe the behavior being investigated, not proof of maliciousness.


## Use case folders
- [SOC-001 — Repeated authentication failures](SOC-001-Repeated-Authentication-Failures/)
- [SOC-002 — Successful login after failures](SOC-002-Successful-Login-After-Failures/)
- [SOC-003 — Encoded PowerShell](SOC-003-Encoded-PowerShell/)

Each use case includes a README covering purpose, implementation, evidence, troubleshooting, lessons and validation, plus separate reusable query and trigger JSON files. Queries are reconstructed from the documented monitor logic and screenshots, not exported monitor definitions. Intended live queries require fresh testing. SOC-004 remains planned.

## Shared validation notes
Review actual extraction ranges rather than the generic last-hour alert panel. Historical replay alert time is not detection latency. All activity was authorised and benign. No credentials or raw configuration exports are published.
