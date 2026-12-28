## SOC-001 — Repeated Windows authentication failures

Manual console unlock test: deliberately entered the wrong password for a lab Administrator account on DC01. Windows 4625 indicated bad password (0xC000006A), local loopback source and unlock context. Grouped six matching finding documents by host and target account; multiple documents may represent one underlying attempt. Fixed replay window: 25 Dec 21:38–21:43 UTC. Alert start 27 Dec 19:53 GMT.

- Monitor type: per bucket; index: `wazuh-findings-v5-system-activity`.
- Filters: `event.code = 4625`, `event.action = authentication-failure`; range on `@timestamp`.
- Composite aggregation `by_host_and_user`: host = `wazuh.agent.name`, account = `user.target.name`.
- Trigger:
```json
{"buckets_path":{"failures":"_count"},"parent_bucket_path":"by_host_and_user","script":{"source":"params.failures >= 5","lang":"painless"}}
```

## Objective
Identify behaviour consistent with the named use case using controlled lab events; support investigation rather than assert compromise. MITRE mapping: T1110 Brute Force.

## Rule and query files
- [Historical replay query](query-replay.json)
- [Intended rolling query](query-live.json)
- [Trigger condition](trigger.json)

These are reconstructed from documented extraction logic; not native exported monitor objects. Monitor schedule: every minute.

## Screenshot evidence
![One active medium-severity SOC-001 alert, zero errors.](02-soc-001-medium-alert.png)

*One active medium-severity SOC-001 alert, zero errors..*

![Per-bucket trigger threshold >=5 and medium severity, before preview.](01b-soc-001-trigger-config.png)

*Per-bucket trigger threshold >=5 and medium severity, before preview..*

![Windows 4625 authentication failure and bad-password status.](00-windows-4625-finding.png)

*Windows 4625 authentication failure and bad-password status..*

![Fixed historical extraction returns six matching findings in one host/account bucket.](01-soc-001-query-six-findings.png)

*Fixed historical extraction returns six matching findings in one host/account bucket..*

![Initial rolling-window extraction returns zero matches.](01a-soc-001-empty-rolling-window.png)

*Initial rolling-window extraction returns zero matches..*

## Troubleshooting and resolution
The initial five-minute rolling query returned zero because the historical events were outside that range. A fixed UTC replay returned the expected bucket of six findings; the trigger produced an alert.

## Lessons learned and triage
A single bad password is not necessarily brute force; multiple findings may duplicate underlying Windows events. Deduplicate by event record ID where appropriate, check source, logon type and account context.

## Validation status
Historical replay and alert generation passed. Planned live controls (not yet run): Fresh five-or-more failure records within five minutes should alert; below threshold should not. Check duplicate findings.
Notification delivery remains pending.
