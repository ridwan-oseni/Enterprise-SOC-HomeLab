# 09 — Wazuh deployment and detection engineering

**Milestone:** 24–27 December 2026 (v0.4)  
**Scope:** authorised, isolated home lab; historical replay validation, not production incident detection.

## Deployment and telemetry

- WS01 joined the lab domain; secure channel and domain-user sign-in were previously verified. WS01 Wazuh enrolment is not yet evidenced.
- Deployed Wazuh 5.0.0 on Ubuntu Server in the SOC zone; verified dashboard access and enrolled DC01 (agent 001).
- Restricted DC01-to-WAZUH01 agent traffic to TCP/1517 in this v5 lab. Confirmed connectivity before enrolment. Older broader rules were disabled.
- Backed up the Windows agent configuration and added Sysmon and PowerShell Operational event channels; restarted WazuhSvc. Windows Security 4624/4625 and Sysmon process records were observed. PowerShell 4104 script-block telemetry remains to be verified.
- Normalized events are available in `wazuh-events-v5-system-activity`; rule-matched findings are available in `wazuh-findings-v5-system-activity`. Do not confuse a finding with a custom monitor alert.

## Detection catalogue

| Use case | Input | Logic | Severity | Historical result | ATT&CK mapping |
|---|---|---|---|---|---|
| SOC-001 | Windows 4625 findings | >=5 failed logon records per host/account within 5 min | 3 Medium | 6 records, 1 alert | T1110 Brute Force |
| SOC-002 | Windows 4625 + 4624 findings | >=5 failures and >=1 success per host/domain/account; latest success after latest failure, within 10 min | 2 High | 6 failure + 2 success records, 1 alert | T1110, T1078 Valid Accounts |
| SOC-003 | Sysmon 1 normalized events | PowerShell executable with exact -EncodedCommand argument, within 10 min | 3 Medium | 1 event, 1 alert | T1059.001 PowerShell |

All three monitors were scheduled every minute, tested with fixed historical UTC range queries and produced dashboard alerts on 27 December. The intended rolling windows below still require confirmation in the saved monitors and fresh positive/negative tests. Notifications are not configured. Mappings describe the behavior being investigated, not proof of maliciousness.

## SOC-001 — Repeated Windows authentication failures

Manual console unlock test: deliberately entered the wrong password for a lab Administrator account on DC01. Windows 4625 indicated bad password (0xC000006A), local loopback source and unlock context. Grouped six matching finding documents by host and target account; multiple documents may represent one underlying attempt. Fixed replay window: 25 Dec 21:38–21:43 UTC. Alert start 27 Dec 19:53 GMT.

- Monitor type: per bucket; index: `wazuh-findings-v5-system-activity`.
- Filters: `event.code = 4625`, `event.action = authentication-failure`; range on `@timestamp`.
- Composite aggregation `by_host_and_user`: host = `wazuh.agent.name`, account = `user.target.name`.
- Trigger:
```json
{"buckets_path":{"failures":"_count"},"parent_bucket_path":"by_host_and_user","script":{"source":"params.failures >= 5","lang":"painless"}}
```

## SOC-002 — Successful login after repeated failures

Correlated the same test's failures with later successful unlock records. Last failure occurred at 21:38:24.759 UTC; latest success 21:39:18.224 UTC (about 53.5 s later). Six failure and two success findings within the 25 Dec 21:38–21:48 UTC replay. One high-severity alert at 27 Dec 21:31 GMT.

- Monitor type: per bucket; same findings index.
- Terms filter: `event.code` in 4625, 4624; range on `@timestamp`.
- Composite `by_host_domain_user`: `wazuh.agent.name`, `user.target.domain`, `user.target.name`.
- Filter subaggregations `failed` (4625) and `succeeded` (4624); max `event.start` as `last_failure` and `last_success` respectively.
- Trigger:
```json
{"buckets_path":{"failed":"failed._count","succeeded":"succeeded._count","last_failure":"failed>last_failure","last_success":"succeeded>last_success"},"parent_bucket_path":"by_host_domain_user","script":{"source":"params.failed >= 5 && params.succeeded >= 1 && params.last_success > params.last_failure","lang":"painless"},"gap_policy":"skip"}
```

This logic is a conservative window-based correlation, not a strict sequence engine; later failures may suppress a match. A genuine success after failures can be normal user behavior. Triage by account, source, logon type, unique Windows event record IDs, time and authorised activity.

## SOC-003 — Encoded PowerShell execution

A harmless Write-Output command was encoded and executed on DC01. Sysmon event 1 recorded process creation, the argument -EncodedCommand, parent PowerShell, and high integrity. The initial Findings search returned no hits for PowerShell; the event index did contain the test record, motivating a custom query monitor. This does not prove the absence of all built-in detections.

Event time 27 Dec 22:21:46.568 UTC; historical search 22:20–22:30 UTC produced one matching record, zero failed shards, 2 ms query time. Alert start 23:16 GMT; one active alert and zero errors observed.

- Monitor type: per query; index: `wazuh-events-v5-system-activity`.
- Filters: `event.dataset = sysmon`, `event.code = 1`, `process.name = powershell.exe`, `process.args = -EncodedCommand`.
- Trigger: `ctx.results[0].hits.total.value >= 1`.
- Intended live extraction query:
```json
{
  "size": 10,
  "track_total_hits": true,
  "query": {
    "bool": {
      "filter": [
        {"term": {"event.dataset": "sysmon"}},
        {"term": {"event.code": "1"}},
        {"term": {"process.name": "powershell.exe"}},
        {"term": {"process.args": "-EncodedCommand"}},
        {"range": {"@timestamp": {"gte": "{{period_end}}||-10m", "lte": "{{period_end}}", "format": "epoch_millis"}}}
      ]
    }
  }
}
```

An encoded command can be legitimate. Examine process ancestry, command contents without executing them, hashes and other telemetry. Exact argument/name matching does not cover all spelling variations or PowerShell editions. Normalized user name and SID differed; inspect original XML before asserting attribution. Process-creation success is not proof that the script completed.

## Operational lessons and follow-up

- Query time range is part of detection logic: the initial rolling window returned zero because the earlier test was outside it. Fixed windows replayed the known data. Alert timestamps from replay are not detection latency.
- Review the actual extraction query rather than the alert panel's generic “last 1 hour” label. Replace fixed ranges with `{{period_end}}||-5m` (SOC-001) or `-10m` (SOC-002/003), upper bound `{{period_end}}`, format `epoch_millis`.
- Resource contention and intermittent connectivity were investigated on the 16 GB host. pfSense restart restored access; repeated e1000 transmit-hang messages on WAZUH01 indicate a network adapter/driver issue, but root cause is unconfirmed. No broad rule changes are justified by this evidence.
- Next: verify rolling monitors, run fresh benign positive and negative controls, deduplicate findings as appropriate, confirm WS01 agent/PowerShell 4104 and notification delivery, then SOC-004 (domain account creation, Windows 4720, T1136.002).
- Original alert screenshots are retained privately; selected redacted copies are now public in the evidence index. No credentials, enrolment tokens or private configuration backups are included.

See [evidence index](../screenshots/README.md) and [MITRE ATT&CK technique catalogue](https://attack.mitre.org/).

## Screenshot validation journal (v0.4.1)

### Deployment
- [01-dns-and-ad-port-tests](../screenshots/v04-endpoint-01-dns-and-ad-port-tests.png) — DNS resolution, AD service discovery and successful TCP connectivity tests.
- [02-domain-join](../screenshots/v04-endpoint-02-domain-join.png) — Windows workstation reports PartOfDomain = True.
- [11-dc01-wazuh-restricted-rule](../screenshots/v04-firewall-11-dc01-wazuh-restricted-rule.png) — Restricted TCP/1517 rule and older disabled Wazuh rules; configuration evidence.
- [01-services-active](../screenshots/v04-wazuh-01-services-active.png) — Manager, indexer and dashboard systemd services report active.
- [02-dashboard-before-enrolment](../screenshots/v04-wazuh-02-dashboard-before-enrolment.png) — Dashboard accessible before agent enrolment; zero agents is expected at this stage.
- [03-agent-port-test](../screenshots/v04-wazuh-03-agent-port-test.png) — Agent TCP/1517 connection succeeds.
- [04-agent-active](../screenshots/v04-wazuh-04-agent-active.png) — Dashboard reports one active Windows agent.
- [05-normalized-agent-metadata](../screenshots/v04-wazuh-05-normalized-agent-metadata.png) — Normalized Windows agent telemetry, with identifiers obscured.

### SOC-001–003 replay
- [00-windows-4625-finding](../screenshots/v04-detections-00-windows-4625-finding.png) — Windows 4625 authentication failure and bad-password status.
- [01a-soc-001-empty-rolling-window](../screenshots/v04-detections-01a-soc-001-empty-rolling-window.png) — Initial rolling-window extraction returns zero matches.
- [01-soc-001-query-six-findings](../screenshots/v04-detections-01-soc-001-query-six-findings.png) — Fixed historical extraction returns six matching findings in one host/account bucket.
- [01b-soc-001-trigger-config](../screenshots/v04-detections-01b-soc-001-trigger-config.png) — Per-bucket trigger threshold >=5 and medium severity, before preview.
- [02-soc-001-medium-alert](../screenshots/v04-detections-02-soc-001-medium-alert.png) — One active medium-severity SOC-001 alert, zero errors.
- [03-soc-002-event-timeline](../screenshots/v04-detections-03-soc-002-event-timeline.png) — Chronological 4625 failures followed by 4624 successes.
- [04-soc-002-failure-aggregation](../screenshots/v04-detections-04-soc-002-failure-aggregation.png) — Eight total findings, six failures, with latest failure time.
- [05-soc-002-success-aggregation](../screenshots/v04-detections-05-soc-002-success-aggregation.png) — Two success findings and latest success time.
- [06-soc-002-trigger-preview](../screenshots/v04-detections-06-soc-002-trigger-preview.png) — High-severity correlation trigger returns the qualifying bucket.
- [07-soc-002-high-alert](../screenshots/v04-detections-07-soc-002-high-alert.png) — SOC-002 high-severity alert generated.
- [08-soc-003-findings-no-match](../screenshots/v04-detections-08-soc-003-findings-no-match.png) — Initial Findings search has no match; this motivated searching normalized events.
- [09-soc-003-normalized-event-query](../screenshots/v04-detections-09-soc-003-normalized-event-query.png) — Sysmon event 1 query matches one record; exact encoded-command argument filter visible.
- [10-soc-003-medium-alert](../screenshots/v04-detections-10-soc-003-medium-alert.png) — SOC-003 medium-severity query monitor alert generated.

