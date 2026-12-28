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

## Objective
Identify behaviour consistent with the named use case using controlled lab events; support investigation rather than assert compromise. MITRE mapping: T1059.001 PowerShell.

## Rule and query files
- [Historical replay query](query-replay.json)
- [Intended rolling query](query-live.json)
- [Trigger condition](trigger.txt)

These are reconstructed from documented extraction logic; not native exported monitor objects. Monitor schedule: every minute.

## Screenshot evidence
![SOC-003 medium-severity query monitor alert generated.](10-soc-003-medium-alert.png)

*SOC-003 medium-severity query monitor alert generated..*

![Initial Findings search has no match; this motivated searching normalized events.](08-soc-003-findings-no-match.png)

*Initial Findings search has no match; this motivated searching normalized events..*

![Sysmon event 1 query matches one record; exact encoded-command argument filter visible.](09-soc-003-normalized-event-query.png)

*Sysmon event 1 query matches one record; exact encoded-command argument filter visible..*

## Troubleshooting and resolution
Initial Threat Hunting Findings search returned no PowerShell match. Querying normalized Sysmon process events instead found the intended one matching record and generated the monitor alert.

## Lessons learned and triage
Encoded commands can be benign. Inspect parent, command contents without execution, integrity and source XML; normalized name and SID differed. Exact matching misses aliases and variant spellings.

## Validation status
Historical replay and alert generation passed. Planned live controls (not yet run): Benign encoded command should alert; ordinary PowerShell without the argument should not. Check alternate flag variants separately.
Notification delivery remains pending.
