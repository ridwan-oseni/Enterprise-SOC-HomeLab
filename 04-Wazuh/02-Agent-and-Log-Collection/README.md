# 02 — DC01 Wazuh agent and log collection

**Milestone:** 24–25 December 2026

## Objective
Forward Windows authentication and process creation telemetry through an explicitly permitted path, then verify ingest before creating detections.

## Implementation
1. Restrict DC01 → WAZUH01 agent communications to TCP/1517 as used by this v5 laboratory; disable older broader Wazuh rules.
2. Test TCP reachability before enrolment.
3. Enrol DC01 (agent 001) and verify active status.
4. Back up the agent configuration privately, add Sysmon and PowerShell Operational event channels, and restart WazuhSvc.
5. Verify normalized agent metadata and Windows Security 4624/4625 plus Sysmon Event 1; script-block event 4104 has not been verified.

![Specific agent rule and older disabled rules](11-dc01-wazuh-restricted-rule.png)

*Specific agent rule and older disabled rules.*
![TCP/1517 connection succeeds](03-agent-port-test.png)

*TCP/1517 connection succeeds.*
![One active Windows agent](04-agent-active.png)

*One active Windows agent.*
![Normalized Windows telemetry metadata](05-normalized-agent-metadata.png)

*Normalized Windows telemetry metadata.*
## Troubleshooting and lessons
Use separate tests for connectivity, agent status and actual event ingestion. TCP reachability does not prove logs are collected. Normalized events and findings are separate datasets: use the correct index for the detection. No private agent configuration, enrolment token or credentials are included.

## Next steps
Verify WS01 enrolment, PowerShell 4104 and log pipeline health using fresh events.
