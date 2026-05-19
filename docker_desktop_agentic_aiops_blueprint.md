# Local / Docker Desktop Agentic AIOps Architecture Blueprint

## 1. Purpose

This design runs the same Agentic AIOps concept on a heavy local machine using Docker Desktop or Docker Engine.

It is meant for:

- POC and development
- SIT-style integration testing
- demo scenarios
- task decomposition before cloud implementation
- validating RAG, agents, remediation logic, evidence packs, HITL approvals, and feedback loops

It is not a replacement for production cloud infrastructure. For production, move the same service boundaries to Kubernetes/OpenShift/AKS/EKS with HA, managed identity/secrets, network policies, managed data stores, and formal RBAC.

---

## 2. Recommended Local Stack

| Capability | Recommended Local Component | Purpose |
|---|---|---|
| Alert ingress | FastAPI Alert Webhook API | Receives Moogsoft/webhook/mock alerts |
| Event backbone | Redpanda/Kafka or RabbitMQ | Async event routing, DLQ, replay |
| Dedup/situation logic | Python service + Redis + MongoDB | Local equivalent of Moogsoft-style grouping |
| Agent orchestration | LangGraph primary, CrewAI optional | Stateful request flow, multi-agent workflow |
| Local LLM | Ollama | Local model runtime |
| Optional cloud LLM | Groq/OpenAI/Azure through LLM gateway | Faster or larger model inference when allowed |
| RAG vector DB | Qdrant | Semantic retrieval |
| Keyword/hybrid retrieval | OpenSearch | Exact terms, incident IDs, log patterns |
| Operational DB | MongoDB | Alerts, situations, agent runs, decisions |
| Workflow checkpoints | PostgreSQL | Durable workflow state and approvals |
| Evidence storage | MinIO | Evidence packs, logs, attachments |
| Cache | Redis | Dedup keys, rate limits, transient state |
| Approval/UI | Streamlit/React/FastAPI dashboard | HITL review and evidence inspection |
| Remediation executor | Python worker | Runs approved runbooks/actions |
| Observability | OpenTelemetry, Prometheus, Grafana | Logs, metrics, traces, dashboards |

---

## 3. Architecture Layers

### 3.1 External Inputs

Use either real integrations or mock data.

- Moogsoft situation webhook/API
- Splunk alerts/logs
- Dynatrace metrics/synthetic events
- Fiserv health check data
- ASM events via Splunk
- Azure Monitor/App Insights events, if available
- GitHub/GitLab/Azure DevOps deployment metadata
- runbooks, RCA documents, historical incidents, change tickets

### 3.2 Ingress and Event Backbone

The Alert Webhook API receives an alert or situation payload.

It must:

1. Validate the schema.
2. Normalize the event into a canonical alert model.
3. Save the raw payload.
4. Publish the event to the event bus.
5. Write invalid payloads to a DLQ.

### 3.3 Context, Memory, and Evidence

Use MongoDB as the local HawkAI/HawkEye operational DB.

Minimum collections:

- `alerts`
- `situations`
- `change_events`
- `deployment_events`
- `maintenance_windows`
- `agent_runs`
- `agent_steps`
- `tool_calls`
- `evidence_packs`
- `confidence_decisions`
- `approval_requests`
- `execution_records`
- `validation_records`
- `feedback_records`

Use MinIO for large evidence artifacts:

- log snapshots
- metric snapshots
- screenshots
- exported RCA evidence
- runbook outputs

### 3.4 RAG Knowledge Layer

The RAG ingestion worker loads runbooks, RCA documents, incident history, change records, and known issue patterns.

Pipeline:

1. Load documents.
2. Extract metadata.
3. Chunk content.
4. Generate embeddings.
5. Store vectors in Qdrant.
6. Store exact terms/ticket IDs in OpenSearch.
7. Validate retrieval with known incident questions.

### 3.5 Model Runtime

Local path:

- Ollama serves the local LLM and optional embedding model.

Optional hybrid path:

- Groq/OpenAI/Azure can be connected through an LLM gateway.
- Keep this provider abstraction outside the agent logic so agents do not depend on one model provider.

### 3.6 Agentic Runtime

Use LangGraph as the default deterministic workflow engine.

Recommended nodes:

1. `guardrail_node`
2. `context_load_node`
3. `noise_filter_node`
4. `correlation_node`
5. `rag_retrieval_node`
6. `diagnostic_rca_node`
7. `remediation_planning_node`
8. `policy_gate_node`
9. `approval_node`
10. `execution_node`
11. `validation_node`
12. `feedback_node`

CrewAI can be added when you want role-based collaboration between agents, but the production-like request flow should still be stateful and checkpointed.

### 3.7 Operator Control and Resolution

The local dashboard should show:

- current situation
- normalized alert
- noise decision
- correlated changes
- retrieved evidence
- RCA hypothesis
- recommended remediation
- confidence score
- policy result
- approval request
- execution status
- validation result
- feedback outcome

### 3.8 Action Layer

Actions should never be arbitrary LLM-generated commands.

Use an action catalog.

Each action should define:

- `action_id`
- `description`
- `allowed_environment`
- `required_role`
- `parameters_schema`
- `precheck`
- `execution_handler`
- `rollback_handler`
- `validation_handler`
- `risk_level`
- `requires_approval`
- `timeout_seconds`
- `max_retries`

### 3.9 Observability and Security

Minimum local controls:

- structured logs
- trace ID per AgentRun
- OpenTelemetry instrumentation
- audit log for every prompt/tool call/approval/action
- secrets in `.env` or Docker secrets
- prompt injection checks
- tool allowlist
- no free-form shell execution
- RBAC simulation for approval users
- evidence retention policy

---

## 4. Detailed Request Flow

1. Alert arrives at `alert-api`.
2. Schema validation runs.
3. Alert is normalized.
4. Raw payload is saved to MongoDB.
5. Alert event is published to the event bus.
6. Dedup service reads the event.
7. Dedup fingerprint is calculated.
8. Redis is checked for duplicate/recent event.
9. Situation is created or updated in MongoDB.
10. Agent orchestrator receives the situation event.
11. AgentRun record is created.
12. Guardrail node checks prompt/data safety.
13. Context loader retrieves alert, situation, change data, maintenance windows, and historical incidents.
14. Noise Filter Agent checks zero-score criteria.
15. If zero score, the system saves the decision and updates/clears the alert through the Moogsoft connector or local emulator.
16. If non-zero, Correlation Agent checks changes/deployments in the lookback window.
17. RAG node retrieves runbooks, RCA docs, similar incidents, and known remediation steps.
18. Diagnostic Agent generates RCA hypotheses with citations/evidence.
19. Remediation Planner maps diagnosis to a pre-approved action.
20. Policy Gate checks RBAC, maintenance window, freeze window, risk, and tool allowlist.
21. Confidence gate applies decision thresholds.
22. If confidence <85%, advisory output is generated.
23. If confidence is 85-96%, HITL approval is requested.
24. If confidence >=97% and policy allows, autonomous execution starts.
25. Runbook executor runs the approved action.
26. Validation Agent checks health, metrics, logs, and alert status.
27. If validation fails, rollback/escalation starts.
28. Outcome is saved to MongoDB and MinIO.
29. Feedback Agent captures SME feedback and action success/failure.
30. RAG sources and confidence logic are refreshed based on approved feedback.

---

## 5. Local Testing Strategy

### Test Group 1: Ingestion

- Send valid alert JSON.
- Send invalid alert JSON.
- Send duplicate alert.
- Send burst of alerts.
- Verify DLQ and retry behavior.

### Test Group 2: Dedup and Situation

- Same alert repeated within window.
- Similar alerts from same CI/application.
- Downstream symptom alert.
- Maintenance-window alert.
- Verify situation grouping and zero-score behavior.

### Test Group 3: RAG

- Query known runbook.
- Query known RCA.
- Query similar incident.
- Query with missing knowledge.
- Validate top-k retrieval quality and evidence citations.

### Test Group 4: Agent Workflow

- Noise-only scenario.
- Change-correlated incident.
- No-change incident.
- Low-confidence RCA.
- High-confidence RCA.
- Missing context scenario.

### Test Group 5: HITL and Resolution

- Advisory path.
- Approval path.
- Rejection path.
- Autonomous path.
- Timeout path.
- Rollback path.

### Test Group 6: Data Saving and Audit

- Verify AgentRun record.
- Verify AgentStep records.
- Verify tool call logs.
- Verify confidence decision.
- Verify evidence pack.
- Verify approval record.
- Verify execution and validation record.
- Verify feedback record.

---

## 6. Suggested Directory Structure

```text
local-agentic-aiops/
  docker-compose.local-agentic-aiops.yml
  .env
  knowledge/
    runbooks/
    rca/
    incidents/
    changes/
  runbooks/
    restart_service.yaml
    clear_cache.yaml
    rollback_deployment.yaml
  services/
    alert-api/
    dedup-situation-service/
    agent-orchestrator/
    rag-ingestion-worker/
    rag-query-service/
    approval-service/
    runbook-executor/
    validation-service/
    aiops-dashboard/
    mock-alert-generator/
  observability/
    prometheus.yml
    otel-collector.yml
    grafana-dashboards/
  tests/
    ingestion/
    rag/
    agents/
    remediation/
```

---

## 7. First Local Build Milestones

### Milestone 1: Platform Boot

- Start MongoDB, Redis, Qdrant, MinIO, Ollama.
- Validate all health endpoints.
- Pull a local LLM model.
- Run one simple prompt through Ollama.

### Milestone 2: Ingestion

- Start Alert API.
- Submit a mock Moogsoft alert.
- Verify raw alert saved.
- Verify event published to bus.

### Milestone 3: Situation

- Start dedup service.
- Submit duplicate alerts.
- Verify situation grouping.
- Verify dedup keys in Redis.

### Milestone 4: RAG

- Load runbooks and RCA docs.
- Generate embeddings.
- Query Qdrant.
- Validate retrieved evidence.

### Milestone 5: Agent Workflow

- Start orchestrator.
- Trigger one situation.
- Verify AgentRun and AgentStep records.
- Verify noise path and non-noise path.

### Milestone 6: HITL and Execution

- Create one safe runbook action.
- Trigger HITL approval.
- Approve through dashboard.
- Execute action.
- Validate recovery.
- Save outcome.

### Milestone 7: Feedback

- Record SME feedback.
- Add accepted RCA/remediation into knowledge store.
- Re-run similar scenario.
- Verify improved retrieval and recommendation.

---

## 8. Key Design Rule

The LLM should recommend, reason, and select from allowed tools. It should not execute arbitrary commands.

All remediation must go through:

```text
RCA → Action Catalog → Policy Gate → Confidence Gate → HITL/Autonomous Decision → Runbook Executor → Validation → Feedback
```
