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

## Objective
Identify behaviour consistent with the named use case using controlled lab events; support investigation rather than assert compromise. MITRE mapping: T1110 Brute Force; T1078 Valid Accounts.

## Rule and query files
- [Historical replay query](query-replay.json)
- [Intended rolling query](query-live.json)
- [Trigger condition](trigger.json)

These are reconstructed from documented extraction logic; not native exported monitor objects. Monitor schedule: every minute.

## Screenshot evidence
![High-severity correlation trigger returns the qualifying bucket.](06-soc-002-trigger-preview.png)

*High-severity correlation trigger returns the qualifying bucket..*

![Two success findings and latest success time.](05-soc-002-success-aggregation.png)

*Two success findings and latest success time..*

![Eight total findings, six failures, with latest failure time.](04-soc-002-failure-aggregation.png)

*Eight total findings, six failures, with latest failure time..*

![SOC-002 high-severity alert generated.](07-soc-002-high-alert.png)

*SOC-002 high-severity alert generated..*

![Chronological 4625 failures followed by 4624 successes.](03-soc-002-event-timeline.png)

*Chronological 4625 failures followed by 4624 successes..*

## Troubleshooting and resolution
The success/failure query needed both event types, aggregation by host/domain/account and event.start maxima to compare order. The historical preview proved the condition; a strict sequence engine is not implied.

## Lessons learned and triage
A successful logon can be legitimate; latest success must be after latest failure. A subsequent failure may suppress the match. Correlate account, source, logon type and distinct records.

## Validation status
Historical replay and alert generation passed. Planned live controls (not yet run): Fresh five failures followed by a success for the same group should alert; four failures, success before failure, or a different user should not.
Notification delivery remains pending.
