# Semantic Kernel AI Intelligence Layer — Integration Access Checklist
Use this checklist to provision access for the current Semantic Kernel-based agent host.
## Core Rule
Agents should reason and select tools. The Semantic Kernel plugin/tool layer must enforce access, schemas, auth, timeout, retry, audit, idempotency, and policy.
## Integration Matrix
| Integration | Direction | Used By | Required Access | Validation |
|---|---|---|---|---|
| Moogsoft Webhook/API | Inbound + outbound | Situation Receiver, Noise, Validation | Read situations/alerts; write notes/status/clear; API token or OAuth | POST sample situation; update one test note; clear only test alert |
| HawkEye / HawkAI DB | Read + write | All agents | CRUD on agent/audit collections; read alert/RCA/change collections | Verify AgentRun, AgentStep, EvidencePack, ConfidenceDecision records |
| Azure AI Search / RAG | Query + optional index | Diagnostic/RAG Agent | Query indexes; ingestion worker has index write permission | Known incident query returns expected top-k evidence |
| GitLab / GitHub / Azure DevOps | Read-only | Correlation Agent | Read repository metadata, deployment status, pipeline history; no repo write | Alert service maps to repo; 24h deployment lookback returns records |
| Change Mgmt / CMDB / Service Catalog | Read-only | Correlation, Policy | Read changes, CIs, service ownership, dependency mapping | Known CR linked to affected service appears in correlation result |
| Maintenance / Freeze Calendar | Read-only | Noise, Policy | Read maintenance windows, freeze windows, business calendar | Planned maintenance alert becomes zero-noise candidate |
| Azure Functions | Invoke + status | Remediation, Validation | Invoke only approved functions; read execution status | Dry-run function executes and returns trace ID/status |
| Durable Functions | Start + query + callback | Remediation, Validation | Start orchestration; query status; receive callback | Start test orchestration; verify checkpoint and completion event |
| Logic Apps | Trigger + callback | Approval, Remediation | HTTP trigger permission; callback endpoint access | Approval workflow sends card and returns approve/reject |
| MFOO Self-Healing | Invoke + status | Remediation | Invoke action by ID; read status/result; no arbitrary command | Run safe test action; result saved in ExecutionRecord |
| Teams / SignalR / Dashboard | Send + callback | HITL, Operator UX | Send card/message; receive response; publish state events | Approve/reject path updates same AgentRun |
| Entra ID / RBAC / Key Vault | Auth + secret read | Agent Host, all tools | Managed identity/service principal; secret get only for required secrets | Token obtained; secret read works; unauthorized tool denied |
| Azure Monitor / App Insights | Write telemetry | All agents/tools | Write logs/traces/metrics; query access for ops only | AgentRun trace visible end-to-end with same trace ID |

## Required Semantic Kernel Plugins

### MoogsoftPlugin
- `get_situation`
- `get_alerts`
- `add_note`
- `update_status`
- `clear_or_suppress_alert`

### HawkAIDatabasePlugin
- `load_context`
- `save_agent_run`
- `save_agent_step`
- `save_evidence_pack`
- `save_decision`
- `save_feedback`

### RagSearchPlugin
- `search_similar_incidents`
- `search_runbooks`
- `search_rca_docs`
- `retrieve_known_fixes`

### ChangeCorrelationPlugin
- `get_recent_deployments`
- `get_repo_commits`
- `get_pipeline_runs`
- `get_change_tickets`
- `map_service_to_repo`

### PolicyPlugin
- `check_rbac`
- `check_maintenance_window`
- `check_freeze_window`
- `check_action_allowlist`
- `check_blast_radius`

### RemediationPlugin
- `invoke_function_action`
- `start_durable_workflow`
- `trigger_logic_app`
- `invoke_mfoo_action`
- `get_execution_status`

### NotificationPlugin
- `send_teams_approval`
- `publish_dashboard_state`
- `send_signalr_update`

### ValidationPlugin
- `check_alert_status`
- `check_health_endpoint`
- `check_metric_recovery`
- `check_synthetic_result`

## Minimum Validation Gates
- A test Moogsoft situation triggers an AgentRun.
- AgentRun, AgentStep, ToolCall, EvidencePack, and ConfidenceDecision records are persisted.
- Correlation Agent reads multiple repos/deployment records with read-only credentials.
- RAG Agent returns expected runbook/RCA evidence for a known incident.
- Remediation Planner cannot invoke any action that is not in the approved action catalog.
- HITL approval returns approve/reject and updates the same AgentRun.
- Function/Durable/Logic/MFOO test action executes with trace ID and status.
- Validation Agent updates execution result and Moogsoft/HawkEye state.
- Every prompt/tool call/action/approval is visible in audit and App Insights/Monitor.
