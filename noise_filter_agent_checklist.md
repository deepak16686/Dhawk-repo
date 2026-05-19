# Noise Filter Agent — Semantic Kernel on Microsoft AI Foundry

This checklist describes only the Noise Agent flow.

| Step | Activity | Integration Used | Validation |
|---|---|---|---|
| 1 | Receive Moogsoft situation | Moogsoft webhook/API | AgentRun created with situation_id and trace_id |
| 2 | Validate schema and source | Semantic Kernel host + guardrail code | Invalid payload rejected and logged |
| 3 | Load alert details | MoogsoftPlugin | Related alerts and current state returned |
| 4 | Load context | HawkAIContextPlugin | Maintenance, suppression, parent situations loaded |
| 5 | Check duplicate/parent situation | HawkAI DB + Moogsoft read | Duplicate candidate evidence captured |
| 6 | Check maintenance/freeze | CalendarPolicyPlugin | Expected alert during window marked as noise candidate |
| 7 | Check transient/auto-resolved | Moogsoft status + alert state | Cleared alert does not continue to RCA |
| 8 | Check downstream symptom | CMDB/topology or parent situations | Downstream symptom routed to suppress/update |
| 9 | Calculate noise score | Rule engine + Foundry model via SK | Structured JSON output produced |
| 10 | Save decision | HawkAI DB | NoiseDecision and ToolCall logs persisted |
| 11 | If score = 0 | Moogsoft update + Dashboard | AI note added; alert suppress/clear candidate visible |
| 12 | If score > 0 | Agent orchestrator | Situation routed to Correlation Agent with evidence |

## Decision Rule

- `Noise Score = 0`: suppress/clear candidate; save evidence; update Moogsoft/HawkEye; do not route to RCA.
- `Noise Score > 0`: useful signal remains; save evidence; route to Correlation Agent.
- `Uncertain`: do not suppress; route forward with warning flag.

The Noise Agent never executes remediation and never performs full RCA.
