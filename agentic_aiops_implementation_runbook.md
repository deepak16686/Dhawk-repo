# Agentic AIOps Implementation Runbook

This runbook converts the architecture/documentation/chat flow into an executable implementation plan. It focuses on implementing the AI setup: Microsoft Agent Framework + Microsoft Foundry Agent Service, RAG, agent data saving, resolution workflow, HITL approval, controlled remediation, validation, rollout, and BAU operations.

## Scope Assumptions

- Telemetry generation is already in place and remains outside the implementation scope.
- Moogsoft remains the event-management and situation-management layer.
- HawkEye/HawkAI DB remains the context and operational memory layer.
- Target agent orchestration uses Microsoft Agent Framework and Microsoft Foundry Agent Service, not a purely Semantic Kernel-centered design.
- RAG grounding uses Azure AI Search with vector, keyword, and semantic retrieval.
- Agent decisions, evidence, confidence, approvals, execution results, validation results, and feedback are persisted.
- Resolution uses controlled approved actions through Azure Functions/Durable Functions and MFOO.
- Operator visibility uses Teams approval, HawkEye dashboard, and Azure SignalR.
- Rollout is phased: Shadow Mode, Assisted Mode, then Autonomous Mode only for approved low-risk scenarios.
- Confidence bands are <85 advisory, 85-96 HITL approval, and >=97 autonomous remediation where policy allows.

## Environment Plan

### DEV

- **Purpose:** Build and developer smoke testing
- **Required Components:** Azure RGs, VNet/private DNS, Key Vault, App Insights, Storage/ADLS, Event Hub, Foundry project, model deployment, Agent Framework runtime, AI Search, HawkAI DB dev, sandbox Moogsoft or simulator, Teams test channel
- **Execution Mode:** Shadow/simulation only
- **Validation:** Can run hello-world agent; synthetic event triggers workflow; all data persisted; no real Moogsoft/infra action.
- **Exit Criteria:** DEV smoke tests and unit tests pass.

### SIT

- **Purpose:** Integration testing with real non-prod endpoints
- **Required Components:** All DEV components plus non-prod Moogsoft, HawkEye, change/deployment APIs, optional Splunk/Dynatrace evidence endpoints, MFOO non-prod
- **Execution Mode:** Shadow + controlled no-op remediation
- **Validation:** Integration/contract tests pass; no unauthorized tool execution; evidence pack complete.
- **Exit Criteria:** SIT integration readiness gate passed.

### UAT / PreProd

- **Purpose:** SME validation and production-like historical replay
- **Required Components:** Production-like resource sizing, historical event replay, production-like RAG sources with non-prod isolation, Teams approver group
- **Execution Mode:** Shadow and Assisted for safe scenarios
- **Validation:** SMEs compare AI recommendations with historical RCA and approve readiness.
- **Exit Criteria:** UAT sign-off and release readiness.

### PROD Shadow

- **Purpose:** Production signal observation without action
- **Required Components:** Prod Foundry, prod Agent Framework runtime, prod AI Search/RAG, prod HawkAI DB, prod Moogsoft integration, prod dashboard
- **Execution Mode:** Agents generate insight only; no automated suppression/remediation
- **Validation:** Recommendation accuracy, evidence quality, no operational changes.
- **Exit Criteria:** Shadow KPIs and SME trust threshold achieved.

### PROD Assisted

- **Purpose:** Human-approved production actions
- **Required Components:** Prod HITL Teams approval, approval groups, policy gate, MFOO/Functions for approved actions
- **Execution Mode:** HITL approval required for execution
- **Validation:** Approvals, execution, validation, audit operate correctly.
- **Exit Criteria:** Assisted success metrics and zero major incidents.

### PROD Autonomous

- **Purpose:** Limited auto-remediation for approved scenarios
- **Required Components:** Allowlisted remediation actions, rollback, validation agent, monitoring, emergency disable switch
- **Execution Mode:** Autonomous only for >=97 confidence and approved low-risk scenarios
- **Validation:** Action executes only when allowlisted; validation passes; rollback/escalation works.
- **Exit Criteria:** Ongoing BAU metrics and monthly governance review.


## Validation Gates

### G00 Scope Gate

- **When:** Before build starts
- **Must validate:** Scope, out-of-scope, success metrics, data classification, environment strategy, access matrix, ADRs
- **Evidence:** Approved design and scope pack
- **Owner:** Solution Architect / PM

### G01 Azure Foundation Gate

- **When:** After core Azure services are deployed
- **Must validate:** RGs, tags, VNet, private DNS, Key Vault, managed identities, Storage/ADLS, Log Analytics, App Insights, Event Hub, diagnostics
- **Evidence:** Azure foundation readiness report
- **Owner:** Cloud Platform Lead

### G02 Foundry Gate

- **When:** After Foundry and Agent Framework setup
- **Must validate:** Foundry project, model deployment, managed identity auth, hello-world agent, workflow simulation, tracing, prompt shielding, quota
- **Evidence:** Foundry readiness report
- **Owner:** AI Platform Lead

### G03 Persistence Gate

- **When:** Before integration testing
- **Must validate:** Operational memory schema, collections/indexes, create/read/update, audit fields, data retention, redaction
- **Evidence:** Data saving readiness report
- **Owner:** Data Architect

### G04 RAG Gate

- **When:** Before Diagnostic Agent is enabled
- **Must validate:** Source inventory, index schema, ingestion, chunking, embedding, hybrid retrieval, semantic ranking, filters, citations, evaluation score
- **Evidence:** RAG readiness report
- **Owner:** AI/Data Lead

### G05 Integration Gate

- **When:** Before full workflow tests
- **Must validate:** Moogsoft inbound/outbound, HawkEye context, change/deployment lookup, maintenance lookup, Teams, SignalR, MFOO, evidence tools
- **Evidence:** Integration readiness report
- **Owner:** Integration Architect

### G06 Agent Workflow Gate

- **When:** Before remediation tests
- **Must validate:** All workflow branches: zero-score, correlation, RCA, advisory, HITL, autonomous, validation, feedback; persistent state and audit
- **Evidence:** Agent workflow readiness report
- **Owner:** AI Lead

### G07 Remediation Gate

- **When:** Before assisted/autonomous execution
- **Must validate:** Approved action catalog, Functions/Durable workflow, MFOO bridge, idempotency, precheck, postcheck, rollback, Moogsoft updates
- **Evidence:** Remediation readiness report
- **Owner:** Automation Lead

### G08 Security Gate

- **When:** Before production shadow
- **Must validate:** RBAC, managed identity, Key Vault, private networking, prompt shielding, tool authorization, audit logging, retention, monitoring, threat model
- **Evidence:** Security sign-off
- **Owner:** Security Lead

### G09 Testing Gate

- **When:** Before go-live
- **Must validate:** Unit, contract, integration, RAG, agent behavior, remediation, HITL, performance, resilience, security, UAT
- **Evidence:** Testing sign-off package
- **Owner:** QA Lead

### G10 Production Shadow Gate

- **When:** Before Assisted Mode
- **Must validate:** Shadow recommendations are useful; no operational changes; KPIs baseline and accuracy review complete
- **Evidence:** Shadow Mode report
- **Owner:** SRE Lead

### G11 Assisted Gate

- **When:** Before Autonomous Mode
- **Must validate:** HITL approval path, execution success rate, rollback, validation, operator trust, no critical defects
- **Evidence:** Assisted Mode sign-off
- **Owner:** Operations Lead

### G12 Autonomous Gate

- **When:** Before enabling auto-remediation
- **Must validate:** Scenario allowlist, confidence >=97, policy gate, post-validation, rollback, emergency disable switch
- **Evidence:** Autonomous enablement approval
- **Owner:** Architecture/SRE/Security


## Step-by-Step Implementation Tasks


## P00 Scope, Design Baseline & Access

### 1. Confirm implementation scope from architecture document and chats (P00-001)

- **Execution:** Lock the target scope: Moogsoft-integrated alert triage, HawkEye/HawkAI context DB, Microsoft Agent Framework + Foundry Agent Service, Azure AI Search RAG, HITL, and controlled self-healing via Azure Functions/Durable Functions/MFOO.
- **Validation / ready check:** Scope document lists in-scope and out-of-scope items; no telemetry/instrumentation replacement is planned.
- **Testing:** Review scope with observability, platform, security, and operations stakeholders; record sign-off.
- **Expected evidence/output:** Approved scope section and stakeholder sign-off.
- **Dependencies:** None
- **Owner / role:** Solution Architect
- **Priority:** High

### 2. Confirm excluded items (P00-002)

- **Execution:** Document that replacement of existing observability, monitoring, and self-healing tooling is out of scope; changes to application instrumentation standards are out of scope.
- **Validation / ready check:** Out-of-scope section is visible in project charter and design document.
- **Testing:** Challenge every backlog item against out-of-scope list; move conflicting items to future backlog.
- **Expected evidence/output:** Out-of-scope register.
- **Dependencies:** None
- **Owner / role:** Solution Architect
- **Priority:** High

### 3. Create environment strategy (P00-003)

- **Execution:** Define DEV, SIT, UAT/PreProd, and PROD environments. For PROD, start with Shadow Mode, then Assisted Mode, then Autonomous Mode for selected scenarios only.
- **Validation / ready check:** Environment matrix includes purpose, resource group, Foundry project, DB, search index, Moogsoft endpoint, Teams channel, and owner.
- **Testing:** Verify each environment has isolated secrets, identities, data stores, and indexes.
- **Expected evidence/output:** Environment matrix with isolation model.
- **Dependencies:** None
- **Owner / role:** Cloud Architect
- **Priority:** High

### 4. Confirm tenant, subscription, and landing zone constraints (P00-004)

- **Execution:** Identify Azure tenant, subscriptions, resource groups, policy assignments, naming standards, tagging standards, networking constraints, private endpoint requirements, and allowed regions.
- **Validation / ready check:** Landing-zone standards are captured before deployment starts.
- **Testing:** Run Azure policy compliance checks after a test resource deployment.
- **Expected evidence/output:** Approved Azure landing-zone checklist.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 5. Confirm data classification and retention (P00-005)

- **Execution:** Classify alert, incident, RCA, change, code/config, operator comments, prompt/response, evidence pack, logs, and remediation output data. Define retention per class.
- **Validation / ready check:** Retention and classification are mapped to MongoDB, Azure AI Search, ADLS, Log Analytics, and App Insights.
- **Testing:** Create sample evidence pack and verify sensitive fields are tagged or masked.
- **Expected evidence/output:** Data classification and retention matrix.
- **Dependencies:** None
- **Owner / role:** Security Architect
- **Priority:** High

### 6. Define business success metrics (P00-006)

- **Execution:** Use success metrics from documentation: Moogsoft alert-volume reduction, auto-suppression percentage, alert-to-change correlation percentage, MTTR reduction, and auto-remediation percentage.
- **Validation / ready check:** Baseline metric capture is possible before AI automation is enabled.
- **Testing:** Pull last 30-90 days of Moogsoft/Splunk/Dynatrace incident data and calculate baseline.
- **Expected evidence/output:** Baseline KPI report.
- **Dependencies:** None
- **Owner / role:** SRE Lead
- **Priority:** High

### 7. Create delivery repository and branching model (P00-007)

- **Execution:** Create Git repository for agent framework code, workflow definitions, infrastructure-as-code, prompt templates, RAG ingestion code, tests, and runbooks.
- **Validation / ready check:** Repository has main, develop, feature branches, CODEOWNERS, PR template, and secrets-scanning enabled.
- **Testing:** Create a test PR and verify branch policies, required reviews, and CI trigger.
- **Expected evidence/output:** Git repository with governance enabled.
- **Dependencies:** None
- **Owner / role:** DevOps Engineer
- **Priority:** High

### 8. Create issue/task tracking structure (P00-008)

- **Execution:** Create epics for foundation, Foundry, RAG, integrations, agent workflows, remediation, HITL/dashboard, security, testing, rollout, and operations.
- **Validation / ready check:** Every task has phase, dependency, owner, environment, and acceptance criteria.
- **Testing:** Import this task list into Jira/Azure DevOps and verify sequencing/dependencies.
- **Expected evidence/output:** Project backlog with epics and milestones.
- **Dependencies:** None
- **Owner / role:** Project Manager
- **Priority:** High

### 9. Create architecture decision records (P00-009)

- **Execution:** Create ADRs for Microsoft Agent Framework, Foundry Agent Service, Azure AI Search, HawkAI DB/MongoDB, Durable Functions, MFOO execution, Teams HITL, and data retention.
- **Validation / ready check:** Each ADR includes decision, options considered, impact, security notes, and rollback/fallback.
- **Testing:** Review ADRs with architecture board.
- **Expected evidence/output:** ADR folder in repo.
- **Dependencies:** None
- **Owner / role:** Solution Architect
- **Priority:** High

### 10. Define persona and access list (P00-010)

- **Execution:** List users and service identities: agent runtime identity, RAG ingestion identity, remediation execution identity, dashboard identity, operations users, approvers, security auditors.
- **Validation / ready check:** Access matrix maps persona to Entra groups, RBAC roles, Moogsoft permissions, DB roles, Search roles, and Teams approval channel.
- **Testing:** Run access review with IAM/security.
- **Expected evidence/output:** Approved identity and access matrix.
- **Dependencies:** None
- **Owner / role:** IAM Engineer
- **Priority:** High


## P01 Azure Foundation & Network

### 11. Create resource groups (P01-011)

- **Execution:** Create resource groups per environment for AI platform, integration/runtime, data/search, monitoring, and networking as required by landing-zone standards.
- **Validation / ready check:** Resource groups exist with approved naming and tags.
- **Testing:** Run az group list or portal validation; verify tags and policy compliance.
- **Expected evidence/output:** Resource group inventory.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 12. Create standard tags and cost allocation (P01-012)

- **Execution:** Apply tags such as app=AgenticAIOps, env, owner, costCenter, dataClassification, supportTeam, lifecycle, criticality.
- **Validation / ready check:** All resources inherit or receive required tags.
- **Testing:** Run Resource Graph query to find untagged resources.
- **Expected evidence/output:** Tag compliance report.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 13. Create VNet and subnets (P01-013)

- **Execution:** Create VNet/subnets for app runtime, private endpoints, integration, data services, and optional jump/build agent subnet.
- **Validation / ready check:** Network CIDR does not overlap with corporate networks; subnets comply with security policy.
- **Testing:** Deploy test private endpoint and validate DNS resolution.
- **Expected evidence/output:** Network design and deployed VNet/subnet list.
- **Dependencies:** None
- **Owner / role:** Network Engineer
- **Priority:** High

### 14. Configure private DNS zones (P01-014)

- **Execution:** Configure private DNS zones for Azure AI Search, Key Vault, Storage, App Service/Functions, Event Hub, and other private endpoint services.
- **Validation / ready check:** Name resolution resolves private IPs from app runtime subnet.
- **Testing:** Run nslookup from test VM/container in VNet.
- **Expected evidence/output:** Private DNS validation output.
- **Dependencies:** None
- **Owner / role:** Network Engineer
- **Priority:** High

### 15. Create Log Analytics workspace (P01-015)

- **Execution:** Create Log Analytics workspace per environment or centralized workspace as per enterprise policy.
- **Validation / ready check:** Workspace is available and connected to diagnostic settings target.
- **Testing:** Send test custom log or function telemetry and verify ingestion.
- **Expected evidence/output:** Log Analytics workspace ID and test log.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 16. Create Application Insights (P01-016)

- **Execution:** Create App Insights for agent runtime, RAG ingestion, dashboard, and remediation functions.
- **Validation / ready check:** Instrumentation key/connection string stored in Key Vault or app settings via managed identity.
- **Testing:** Deploy a sample function and confirm traces appear.
- **Expected evidence/output:** App Insights trace sample.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 17. Create Azure Storage / ADLS Gen2 (P01-017)

- **Execution:** Create storage account with hierarchical namespace for long-term evidence packs, raw RAG documents, parsed chunks, execution logs, and model evaluation datasets.
- **Validation / ready check:** Storage has private endpoint, firewall restriction, encryption, and lifecycle policy.
- **Testing:** Upload test evidence JSON and verify read/write from runtime identity.
- **Expected evidence/output:** Storage account, containers, lifecycle policy.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 18. Create Azure Key Vault (P01-018)

- **Execution:** Create Key Vault for secrets, API credentials, certificates, and non-managed identity secrets such as Moogsoft credentials if required.
- **Validation / ready check:** Key Vault uses RBAC/access policy per standard, private endpoint, soft delete, purge protection.
- **Testing:** Add test secret and retrieve from app using managed identity.
- **Expected evidence/output:** Key Vault secret-read validation.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 19. Create user-assigned managed identities (P01-019)

- **Execution:** Create separate identities for agent runtime, RAG ingestion, remediation execution, dashboard/API, and CI/CD deployment.
- **Validation / ready check:** Each identity has least-privilege RBAC assigned directly where possible.
- **Testing:** Validate token acquisition and denied access to unauthorized resources.
- **Expected evidence/output:** Managed identity inventory and RBAC assignments.
- **Dependencies:** None
- **Owner / role:** IAM Engineer
- **Priority:** High

### 20. Configure diagnostic settings (P01-020)

- **Execution:** Enable diagnostic logs for Key Vault, Storage, Functions/App Service, AI Search, Event Hub, Foundry, and networking resources where supported.
- **Validation / ready check:** Logs flow to Log Analytics or enterprise SIEM.
- **Testing:** Trigger test operation per service and verify audit record.
- **Expected evidence/output:** Diagnostic settings report.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 21. Create Azure Event Hub or event bus (P01-021)

- **Execution:** Create Event Hub namespace/topic for Moogsoft situation events and agent workflow triggers. This decouples event ingestion from agent execution.
- **Validation / ready check:** Event Hub has private networking, capture if required, consumer groups for workflow, monitoring, replay/test.
- **Testing:** Publish a sample Moogsoft situation event and consume it from test consumer.
- **Expected evidence/output:** Event Hub namespace and sample consumed event.
- **Dependencies:** None
- **Owner / role:** Integration Engineer
- **Priority:** High

### 22. Configure CI/CD service connection (P01-022)

- **Execution:** Create service connection/federated credential for pipeline deployment with least privilege.
- **Validation / ready check:** Pipeline can deploy to DEV only initially.
- **Testing:** Run a dry-run IaC deployment.
- **Expected evidence/output:** Successful pipeline dry run.
- **Dependencies:** None
- **Owner / role:** DevOps Engineer
- **Priority:** High


## P02 Microsoft Foundry & Agent Framework Setup

### 23. Create Microsoft Foundry project (P02-023)

- **Execution:** Create a Foundry project/workspace for DEV. Repeat with environment-specific projects for SIT/UAT/PROD or follow approved isolation model.
- **Validation / ready check:** Project is visible in Foundry portal; RBAC assigned to engineering and runtime identities.
- **Testing:** Open Foundry portal and verify project, hub/resource connection, and access.
- **Expected evidence/output:** Foundry project screenshot/export.
- **Dependencies:** None
- **Owner / role:** AI Platform Engineer
- **Priority:** High

### 24. Deploy model(s) (P02-024)

- **Execution:** Deploy approved model(s) for agent reasoning and optional embedding model. Define model deployment names per environment.
- **Validation / ready check:** Model deployment shows healthy state and available quota/TPM/RPM.
- **Testing:** Run a simple chat/completion call from portal and from code using managed identity.
- **Expected evidence/output:** Successful model response and latency record.
- **Dependencies:** None
- **Owner / role:** AI Platform Engineer
- **Priority:** High

### 25. Configure Foundry Agent Service (P02-025)

- **Execution:** Enable or configure Foundry Agent Service for building/deploying/hosting agents. Define whether agents are hosted in Foundry or app-hosted with Agent Framework.
- **Validation / ready check:** Service is available; agent project can create hosted agent or connect code-based agent.
- **Testing:** Create a minimal hello-world agent and test run.
- **Expected evidence/output:** Hello-world Foundry agent run log.
- **Dependencies:** None
- **Owner / role:** AI Platform Engineer
- **Priority:** High

### 26. Create Agent Framework project skeleton (P02-026)

- **Execution:** Create code project using Microsoft Agent Framework. Add modules for workflow graph, agents, tools, models, persistence, tests, and config.
- **Validation / ready check:** Project builds locally; dependencies pinned; configuration loaded from environment/Key Vault.
- **Testing:** Run unit test for a no-op workflow.
- **Expected evidence/output:** Build output and passing no-op test.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 27. Map current Semantic Kernel plugins to Agent Framework tools (P02-027)

- **Execution:** Inventory current SK plugins and map to target Agent Framework tools: RAGSearchTool, HawkEyeContextTool, MoogsoftTool, ChangeLookupTool, TeamsApprovalTool, RemediationTool, ValidationTool, AuditTool.
- **Validation / ready check:** Each current plugin has target owner, interface, auth method, and test case.
- **Testing:** Review mapping with current SK developers.
- **Expected evidence/output:** Plugin-to-tool migration matrix.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 28. Define workflow graph (P02-028)

- **Execution:** Define graph nodes: InputNormalizer, Shielding, ContextLoader, NoiseFilter, Correlation, RAGDiagnostic, RemediationPlanner, PolicyGate, HITLApproval, Execution, Validation, Feedback, Audit.
- **Validation / ready check:** Graph contains decision branches for score=0, score>0, <85%, 85-96%, >=97%, approval approve/reject, execution success/failure.
- **Testing:** Run graph simulation with hardcoded alert payload and validate branch routing.
- **Expected evidence/output:** Workflow graph definition and simulation output.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 29. Configure Foundry tracing and AI observability (P02-029)

- **Execution:** Enable traces for agent calls, tool calls, token use, latency, errors, and workflow run IDs. Connect to App Insights/Azure Monitor as available.
- **Validation / ready check:** Trace includes correlation ID from Moogsoft situation ID through all steps.
- **Testing:** Run sample agent call and verify trace spans appear.
- **Expected evidence/output:** Trace screenshot/log query.
- **Dependencies:** None
- **Owner / role:** AI Platform Engineer
- **Priority:** High

### 30. Configure content safety/prompt shielding (P02-030)

- **Execution:** Enable prompt validation, shielding, prompt-injection checks, and forbidden instruction handling before the agent uses retrieved content or executes tools.
- **Validation / ready check:** Injected instructions in runbook/evidence do not override system/tool policies.
- **Testing:** Run prompt-injection test case with malicious runbook text.
- **Expected evidence/output:** Prompt shielding block/flag evidence.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 31. Validate Foundry readiness gate (P02-031)

- **Execution:** Run readiness validation: Foundry project exists, model deployment responds, agent service works, workflow project builds, managed identity auth works, tracing works, content safety triggers, quota is adequate.
- **Validation / ready check:** All Foundry readiness checks are green before RAG and integrations are wired.
- **Testing:** Execute DEV readiness script and store results.
- **Expected evidence/output:** Foundry readiness report.
- **Dependencies:** Previous P02 tasks
- **Owner / role:** AI Platform Engineer
- **Priority:** High


## P03 Agent Data Saving & Operational Memory

### 32. Design operational memory data model (P03-032)

- **Execution:** Define collections/tables: AlertSituation, ContextSnapshot, AgentRun, AgentStep, ToolCall, EvidencePack, ConfidenceDecision, ApprovalRequest, ActionPlan, ExecutionRecord, ValidationResult, FeedbackRecord, AuditEvent.
- **Validation / ready check:** Data model includes IDs, timestamps, tenant/app/env, severity, source, correlation ID, status, TTL/retention, and audit fields.
- **Testing:** Review schema with database, security, and operations teams.
- **Expected evidence/output:** Approved data model document.
- **Dependencies:** None
- **Owner / role:** Data Architect
- **Priority:** High

### 33. Create HawkEye/HawkAI DB connection (P03-033)

- **Execution:** Set up connection to existing HawkEye/HawkAI MongoDB or create target operational DB if needed. Create environment-specific database/schema.
- **Validation / ready check:** Runtime identity or secure credentials can connect with least privilege.
- **Testing:** Run connectivity test from app runtime subnet.
- **Expected evidence/output:** DB connectivity validation log.
- **Dependencies:** None
- **Owner / role:** Database Engineer
- **Priority:** High

### 34. Create collections and indexes (P03-034)

- **Execution:** Create indexes on situationId, alertId, runId, appId, environment, status, createdAt, changeId, correlationId, confidenceBand, actionType.
- **Validation / ready check:** Indexes support common queries and TTL policies where approved.
- **Testing:** Insert 100 sample records and run query performance tests.
- **Expected evidence/output:** DB index list and query timings.
- **Dependencies:** None
- **Owner / role:** Database Engineer
- **Priority:** High

### 35. Implement persistence service (P03-035)

- **Execution:** Build code layer to save and read AgentRun, AgentStep, ToolCall, EvidencePack, ConfidenceDecision, Approval, Execution, Validation, and Feedback.
- **Validation / ready check:** Persistence handles retries, idempotency, duplicate run IDs, and redaction.
- **Testing:** Run unit tests for create/read/update and duplicate handling.
- **Expected evidence/output:** Persistence test results.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 36. Implement context snapshot capture (P03-036)

- **Execution:** When a workflow starts, capture the alert/situation payload, Moogsoft metadata, HawkEye context, maintenance window, and change lookup input into a ContextSnapshot.
- **Validation / ready check:** Every workflow has immutable starting context saved before agent reasoning.
- **Testing:** Run sample alert and verify context snapshot saved before Noise Filter step.
- **Expected evidence/output:** ContextSnapshot record.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 37. Implement evidence pack persistence (P03-037)

- **Execution:** Persist similar incidents, correlated changes, logs/metrics references, RCA summary, recommended actions, confidence rationale, and impact analysis.
- **Validation / ready check:** Evidence pack can be opened from dashboard/Teams approval and audited later.
- **Testing:** Run RCA scenario and verify evidence pack contents and links.
- **Expected evidence/output:** EvidencePack JSON and UI link.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 38. Implement feedback persistence (P03-038)

- **Execution:** Capture SME approve/reject, comments, remediation success/failure, validation output, rollback, and final incident outcome.
- **Validation / ready check:** Feedback links to the original AgentRun and action plan.
- **Testing:** Run approve/reject tests and verify feedback records.
- **Expected evidence/output:** FeedbackRecord entries.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 39. Create data-saving readiness gate (P03-039)

- **Execution:** Validate all required collections, indexes, write/read permissions, sample records, data retention, and auditability.
- **Validation / ready check:** No agent workflow proceeds to integration testing without persistent run trace.
- **Testing:** Execute data persistence smoke test across all record types.
- **Expected evidence/output:** Data saving readiness report.
- **Dependencies:** Previous P03 tasks
- **Owner / role:** Data Architect
- **Priority:** High


## P04 RAG Knowledge Store & Retrieval

### 40. Inventory RAG source systems (P04-040)

- **Execution:** List all RAG sources: incident history, Moogsoft situations, RCA documents, runbooks, change logs, deployment records, Azure activity logs, maintenance windows, code/config deployment metadata, and operator knowledge.
- **Validation / ready check:** Each source has owner, access method, refresh frequency, format, security classification, and retention.
- **Testing:** Validate access to each source from RAG ingestion identity.
- **Expected evidence/output:** RAG source inventory.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 41. Define RAG document schema (P04-041)

- **Execution:** Define fields: docId, sourceType, title, content, chunkText, appId, serviceId, environment, severity, timeRange, changeId, runbookId, incidentId, tags, accessScope, createdAt, updatedAt, vector.
- **Validation / ready check:** Schema supports filtering by app/env/service/source/severity/change window.
- **Testing:** Run design review with search and security teams.
- **Expected evidence/output:** Approved Azure AI Search index schema.
- **Dependencies:** None
- **Owner / role:** Data Architect
- **Priority:** High

### 42. Create Azure AI Search service (P04-042)

- **Execution:** Create Azure AI Search service per environment with required tier/capacity, private endpoint, RBAC, diagnostic logging, and replica/partition sizing.
- **Validation / ready check:** Search endpoint is reachable from RAG ingestion and agent runtime.
- **Testing:** Run connectivity test from runtime and deny public access where required.
- **Expected evidence/output:** AI Search service readiness check.
- **Dependencies:** None
- **Owner / role:** Cloud Platform Engineer
- **Priority:** High

### 43. Create search index with vector and semantic config (P04-043)

- **Execution:** Create index supporting keyword fields, filterable metadata, vector field, semantic configuration, scoring profiles if needed.
- **Validation / ready check:** Index accepts documents and supports hybrid query and semantic reranking.
- **Testing:** Upload sample docs and run keyword, vector, hybrid, and semantic queries.
- **Expected evidence/output:** Search index query results.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 44. Build document extraction pipeline (P04-044)

- **Execution:** Create ingestion for runbooks, RCA docs, incidents, change logs, and Moogsoft situation history. Normalize content and metadata.
- **Validation / ready check:** Documents are parsed without losing title, source link, app/env, and timestamp metadata.
- **Testing:** Run ingestion on sample documents; inspect parsed chunks.
- **Expected evidence/output:** Parsed document/chunk output.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 45. Implement chunking strategy (P04-045)

- **Execution:** Chunk documents into retrieval-sized sections. Preserve hierarchical metadata such as incident ID, service, problem summary, action taken, and result.
- **Validation / ready check:** Chunks fit embedding token limits and preserve enough context for RCA.
- **Testing:** Run chunk quality review on 10 RCA docs and 10 runbooks.
- **Expected evidence/output:** Chunking quality sample report.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 46. Implement embedding/vectorization (P04-046)

- **Execution:** Generate embeddings using approved embedding model or integrated vectorization. Store vectors in Azure AI Search vector field.
- **Validation / ready check:** Embedding dimensions match index definition and query vectorizer.
- **Testing:** Index sample chunks and verify vector search returns conceptually similar records.
- **Expected evidence/output:** Vector search validation output.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 47. Implement hybrid retrieval tool (P04-047)

- **Execution:** Build RAGSearchTool for Agent Framework. It should accept appId, env, alert summary, symptoms, time window, and filters; execute hybrid keyword + vector search; apply semantic ranking; return top evidence with citations.
- **Validation / ready check:** Tool output schema is deterministic and includes source URL/ID, rank, score, snippet, metadata, and reason.
- **Testing:** Run unit test with known query and verify expected incident/runbook appears in top results.
- **Expected evidence/output:** RAGSearchTool test result.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 48. Implement retrieval filters and access control (P04-048)

- **Execution:** Apply tenant/app/environment/security filters so agents only retrieve authorized knowledge.
- **Validation / ready check:** Cross-app or cross-tenant data is blocked unless explicitly allowed.
- **Testing:** Run negative test querying restricted app data.
- **Expected evidence/output:** Access-control test evidence.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 49. Create RAG evaluation dataset (P04-049)

- **Execution:** Prepare test questions from known alerts and incidents with expected RCA/runbook references.
- **Validation / ready check:** Dataset includes positive, negative, ambiguous, no-result, and prompt-injection examples.
- **Testing:** Run evaluation and calculate top-k recall, groundedness, citation accuracy, and answer relevance.
- **Expected evidence/output:** RAG evaluation dataset and baseline score.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 50. Validate RAG readiness gate (P04-050)

- **Execution:** Verify source inventory, index schema, ingestion, chunking, embedding, hybrid retrieval, semantic ranking, filters, citation output, and evaluation scores.
- **Validation / ready check:** Diagnostic agent cannot be enabled until RAG readiness gate passes.
- **Testing:** Run full RAG readiness script and review results.
- **Expected evidence/output:** RAG readiness report.
- **Dependencies:** Previous P04 tasks
- **Owner / role:** AI Platform Engineer
- **Priority:** High


## P05 System Integrations

### 51. Integrate Moogsoft event pull or webhook (P05-051)

- **Execution:** Configure Moogsoft to send new/updated situations to Event Hub or workflow trigger endpoint, or implement polling if webhook is not available.
- **Validation / ready check:** Agent workflow receives canonical situation payload with unique situationId.
- **Testing:** Create test situation in Moogsoft and verify event received once.
- **Expected evidence/output:** Received event log with situationId.
- **Dependencies:** None
- **Owner / role:** Integration Engineer
- **Priority:** High

### 52. Integrate Moogsoft Graze/API update (P05-052)

- **Execution:** Build MoogsoftTool for read situation, update notes, attach evidence, set status, suppress/clear alert where authorized.
- **Validation / ready check:** Tool requires explicit tool authorization and idempotency key.
- **Testing:** Run test update on non-production situation.
- **Expected evidence/output:** Moogsoft test situation updated.
- **Dependencies:** None
- **Owner / role:** Integration Engineer
- **Priority:** High

### 53. Integrate HawkEye/HawkAI context lookup (P05-053)

- **Execution:** Build HawkEyeContextTool to retrieve alert history, situations, incidents, RCA, change management, code/config deployments, maintenance windows, and approved remediation actions.
- **Validation / ready check:** Tool returns structured context and handles missing data safely.
- **Testing:** Run lookup for known situation and verify all expected context objects returned.
- **Expected evidence/output:** Context lookup output.
- **Dependencies:** None
- **Owner / role:** Integration Engineer
- **Priority:** High

### 54. Integrate change/deployment sources (P05-054)

- **Execution:** Connect Azure DevOps/GitHub/GitLab/Jenkins/code deployment metadata, IaC deployment history, Azure Activity Logs, and change management tickets.
- **Validation / ready check:** Correlation lookup can search last 24 hours by app/service/environment/config item.
- **Testing:** Inject known deployment record and verify correlation tool finds it.
- **Expected evidence/output:** Change lookup test result.
- **Dependencies:** None
- **Owner / role:** DevOps Engineer
- **Priority:** High

### 55. Integrate maintenance window source (P05-055)

- **Execution:** Connect maintenance window calendar/source used by operations or HawkEye.
- **Validation / ready check:** Noise Filter and Policy Gate can determine whether an alert is inside an approved maintenance window.
- **Testing:** Create test alert during maintenance window and verify maintenance flag.
- **Expected evidence/output:** Maintenance window validation output.
- **Dependencies:** None
- **Owner / role:** SRE Engineer
- **Priority:** High

### 56. Integrate Splunk evidence lookup (P05-056)

- **Execution:** Build optional SplunkLogTool for evidence only if direct log evidence is required beyond Moogsoft. Scope queries, time ranges, and RBAC.
- **Validation / ready check:** Tool returns log links/snippets, not excessive raw data.
- **Testing:** Run test query for known alert timestamp and verify evidence link.
- **Expected evidence/output:** Splunk evidence result.
- **Dependencies:** None
- **Owner / role:** Observability Engineer
- **Priority:** High

### 57. Integrate Dynatrace evidence lookup (P05-057)

- **Execution:** Build optional DynatraceMetricTool/SyntheticTool for metric/synthetic evidence. Use it for evidence pack, not duplicate event ingestion.
- **Validation / ready check:** Tool returns metric/synthetic status and link to dashboard.
- **Testing:** Run test query for known entity and verify metric link.
- **Expected evidence/output:** Dynatrace evidence result.
- **Dependencies:** None
- **Owner / role:** Observability Engineer
- **Priority:** High

### 58. Integrate Teams approval channel (P05-058)

- **Execution:** Create Teams channel and bot/webhook/Graph integration for HITL approval cards with approve/reject/comment buttons.
- **Validation / ready check:** Approval request includes situation, RCA, confidence, recommended action, impact, rollback, and evidence link.
- **Testing:** Send test approval card and capture approval response.
- **Expected evidence/output:** Teams approval test evidence.
- **Dependencies:** None
- **Owner / role:** Collaboration Engineer
- **Priority:** High

### 59. Integrate Azure SignalR (P05-059)

- **Execution:** Set up SignalR service for real-time updates to HawkEye dashboard and operator views.
- **Validation / ready check:** Dashboard receives workflow state updates: started, triaged, RCA generated, approval pending, executing, validated, closed.
- **Testing:** Run sample workflow and verify live updates.
- **Expected evidence/output:** SignalR event trace.
- **Dependencies:** None
- **Owner / role:** App Engineer
- **Priority:** High

### 60. Integrate MFOO/self-healing execution path (P05-060)

- **Execution:** Build MFOO bridge or tool to invoke only approved healing scripts/runbooks. No direct unauthorized application infra action.
- **Validation / ready check:** MFOO receives signed/idempotent request and returns execution status.
- **Testing:** Run non-prod approved no-op/remediation test.
- **Expected evidence/output:** MFOO execution test result.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 61. Validate integration readiness gate (P05-061)

- **Execution:** Verify Moogsoft inbound/outbound, HawkEye, change/deployment, maintenance, Teams, SignalR, MFOO, and optional Splunk/Dynatrace tools.
- **Validation / ready check:** Every integration has positive and negative auth test.
- **Testing:** Run integration smoke test suite.
- **Expected evidence/output:** Integration readiness report.
- **Dependencies:** Previous P05 tasks
- **Owner / role:** Integration Architect
- **Priority:** High


## P06 Agent Workflow Implementation

### 62. Implement canonical alert/situation payload (P06-062)

- **Execution:** Define and implement normalized payload from Moogsoft to agent workflow: situationId, alerts, source, app/service/env, severity, timestamps, symptoms, CI, affected entity, raw links.
- **Validation / ready check:** All agents consume normalized payload and avoid source-specific parsing.
- **Testing:** Run schema validation on sample payloads from all telemetry sources.
- **Expected evidence/output:** Canonical payload schema and validation results.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 63. Implement input validation node (P06-063)

- **Execution:** Validate required fields, schema version, timestamp freshness, duplicate event ID, and authorized source.
- **Validation / ready check:** Invalid payloads are rejected or routed to manual review safely.
- **Testing:** Test missing situationId, invalid severity, stale event, duplicate event.
- **Expected evidence/output:** Input validation test report.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 64. Implement prompt validation and shielding node (P06-064)

- **Execution:** Scan alert text, retrieved docs, operator notes, and runbook text for malicious instructions or unsafe requests.
- **Validation / ready check:** Prompt injection is flagged and evidence remains untrusted until sanitized.
- **Testing:** Run malicious prompt embedded in alert description and retrieved runbook.
- **Expected evidence/output:** Shielding test log.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 65. Implement context loader node (P06-065)

- **Execution:** Load HawkEye/HawkAI context, maintenance windows, prior incidents, change context, runbook mappings, and service metadata.
- **Validation / ready check:** Context snapshot is persisted before reasoning.
- **Testing:** Run known situation and verify context snapshot includes expected fields.
- **Expected evidence/output:** Context loader output.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 66. Implement Noise Filter Agent (P06-066)

- **Execution:** Agent evaluates zero-score criteria: duplicate/appended alert in Moogsoft, active maintenance window, known transient auto-resolving pattern, downstream symptom of existing root alert.
- **Validation / ready check:** Agent returns score, reason code, evidence, and recommended action: clear/suppress or continue.
- **Testing:** Run tests for duplicate, maintenance, transient, downstream symptom, and valid alert.
- **Expected evidence/output:** NoiseFilter output and test results.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 67. Implement zero-score suppression action (P06-067)

- **Execution:** If score=0 and policy allows, update Moogsoft via Graze/API to suppress/clear or add note. In Shadow Mode, simulate only.
- **Validation / ready check:** Moogsoft update is idempotent and audit logged.
- **Testing:** Run Shadow test and Assisted test for zero-score alert.
- **Expected evidence/output:** Moogsoft note/status update and audit event.
- **Dependencies:** None
- **Owner / role:** Integration Engineer
- **Priority:** High

### 68. Implement Correlation Agent (P06-068)

- **Execution:** Agent maps alert to recent changes/deployments using 24-hour lookback by app, service, CI, environment, change window, deployment ID, and Azure Activity Logs.
- **Validation / ready check:** Output includes correlated change candidates, confidence, and rationale.
- **Testing:** Run alert with known deployment and alert with unrelated deployment.
- **Expected evidence/output:** Correlation result with confidence and evidence.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 69. Implement Diagnostic Agent (P06-069)

- **Execution:** Agent uses RAGSearchTool and context to generate RCA hypothesis, impact, evidence references, similar incidents, and likely root cause.
- **Validation / ready check:** RCA is grounded in retrieved evidence and uses citations/source IDs.
- **Testing:** Run known incident and verify RCA references expected runbook/RCA.
- **Expected evidence/output:** Diagnostic RCA output.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 70. Implement Remediation Agent (P06-070)

- **Execution:** Agent maps RCA to predefined approved remediation actions. It must not invent actions. It calculates confidence and required mode: advisory/HITL/autonomous.
- **Validation / ready check:** Output includes action ID, prerequisites, risk, impact, rollback, execution path, confidence score.
- **Testing:** Run known auto-heal scenario and unknown scenario.
- **Expected evidence/output:** ActionPlan and confidence output.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 71. Implement Policy Gate (P06-071)

- **Execution:** Validate RBAC, tool authorization, maintenance/freeze/change windows, business calendar, production restrictions, service criticality, dependency impact, and approved action catalog.
- **Validation / ready check:** Policy gate blocks unauthorized or unsafe action even if confidence is high.
- **Testing:** Run tests for freeze window, unauthorized tool, prod-critical service, non-approved action.
- **Expected evidence/output:** Policy decision records.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 72. Implement Confidence Decision node (P06-072)

- **Execution:** Apply threshold: >=97 autonomous remediation, 85-96 human approval required, <85 advisory only. Include noise score and remediation confidence.
- **Validation / ready check:** Decision is persisted with rationale and evidence reference.
- **Testing:** Run boundary tests at 84, 85, 96, 97 scores.
- **Expected evidence/output:** ConfidenceDecision records.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 73. Implement HITL request node (P06-073)

- **Execution:** For 85-96 or policy-required actions, create Teams approval request and pause workflow until response or timeout.
- **Validation / ready check:** Request includes full evidence pack and approval expiry.
- **Testing:** Run approve, reject, timeout, and invalid approver tests.
- **Expected evidence/output:** ApprovalRequest and response records.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 74. Implement advisory output node (P06-074)

- **Execution:** For <85 or blocked action, write recommendation to Moogsoft/HawkEye dashboard with no automated action.
- **Validation / ready check:** Advisory output clearly states no action executed.
- **Testing:** Run low-confidence scenario and verify dashboard/Moogsoft note.
- **Expected evidence/output:** Advisory record and UI output.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 75. Implement autonomous execution routing (P06-075)

- **Execution:** For >=97 and policy allowed, route to execution node automatically in Autonomous Mode. In Shadow/Assisted, simulate or require approval according to environment mode.
- **Validation / ready check:** Autonomous execution cannot be enabled globally; scenario allowlist is enforced.
- **Testing:** Run same scenario across Shadow, Assisted, and Autonomous config.
- **Expected evidence/output:** Mode-specific execution evidence.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 76. Implement Validation Agent (P06-076)

- **Execution:** After remediation, validate alert cleared, metric/log condition improved, service health is stable, and no new critical downstream alert appeared.
- **Validation / ready check:** Validation result determines close, retry, rollback, or escalate.
- **Testing:** Run success and failed validation scenarios.
- **Expected evidence/output:** ValidationResult records.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 77. Implement Feedback Agent (P06-077)

- **Execution:** Capture operator action, confidence accuracy, outcome, success/failure, false positive/negative, and update operational memory/RAG backlog.
- **Validation / ready check:** Feedback is persisted and included in future improvement queue.
- **Testing:** Run approve/reject/success/failure feedback scenarios.
- **Expected evidence/output:** Feedback records and learning queue.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 78. Validate agent workflow readiness gate (P06-078)

- **Execution:** Run complete workflow with synthetic alert for each branch: zero-score, correlated RCA, advisory, HITL approved, HITL rejected, autonomous, validation fail.
- **Validation / ready check:** All branches persist state and audit records.
- **Testing:** Execute workflow branch test suite.
- **Expected evidence/output:** Agent workflow readiness report.
- **Dependencies:** Previous P06 tasks
- **Owner / role:** AI Lead
- **Priority:** High


## P07 Resolution & Self-Healing Execution

### 79. Create approved remediation action catalog (P07-079)

- **Execution:** Define action IDs, descriptions, eligible apps/services/envs, required approvals, scripts/runbooks, inputs, prechecks, postchecks, rollback, risk level, owner.
- **Validation / ready check:** Only cataloged actions can be recommended/executed.
- **Testing:** Review catalog with app owners and operations.
- **Expected evidence/output:** Approved action catalog.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 80. Create Azure Functions for action execution (P07-080)

- **Execution:** Implement Azure Functions for approved action wrappers or MFOO bridge. Use managed identity and Key Vault references.
- **Validation / ready check:** Functions do not accept arbitrary script names or free-form commands.
- **Testing:** Invoke no-op action and verify strict input validation.
- **Expected evidence/output:** Function execution log.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 81. Create Durable Functions orchestration (P07-081)

- **Execution:** Use Durable Functions for long-running remediation with precheck, execute, poll status, postcheck, validation, retry, rollback, and final update.
- **Validation / ready check:** Workflow state survives restarts and failures.
- **Testing:** Run long-running test and restart host during execution if possible.
- **Expected evidence/output:** Durable orchestration history.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 82. Implement idempotency and concurrency controls (P07-082)

- **Execution:** Use idempotency keys based on situationId/actionId/runId. Prevent duplicate execution for same active situation/action.
- **Validation / ready check:** Concurrent duplicate requests are rejected or joined.
- **Testing:** Send same execution request multiple times concurrently.
- **Expected evidence/output:** Idempotency test result.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 83. Implement precheck logic (P07-083)

- **Execution:** Precheck verifies service state, maintenance/freeze window, dependency state, existing incident, and action applicability before execution.
- **Validation / ready check:** Action is blocked if precheck fails.
- **Testing:** Run precheck pass/fail tests.
- **Expected evidence/output:** Precheck result records.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 84. Implement rollback path (P07-084)

- **Execution:** Define rollback per action or escalation if rollback is not safe. Store rollback steps in action catalog.
- **Validation / ready check:** Rollback can be triggered on execution or validation failure where approved.
- **Testing:** Run rollback test for controlled non-prod action.
- **Expected evidence/output:** Rollback execution evidence.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 85. Implement Moogsoft update after execution (P07-085)

- **Execution:** Write action started, action completed, validation passed/failed, and final status to Moogsoft and HawkEye.
- **Validation / ready check:** Moogsoft situation shows clear timeline.
- **Testing:** Run action and verify notes/status/history.
- **Expected evidence/output:** Moogsoft execution timeline.
- **Dependencies:** None
- **Owner / role:** Integration Engineer
- **Priority:** High

### 86. Validate remediation readiness gate (P07-086)

- **Execution:** Verify catalog, Functions, Durable workflow, MFOO bridge, idempotency, precheck, postcheck, rollback, and Moogsoft updates.
- **Validation / ready check:** No remediation action enters Assisted/Autonomous mode before gate passes.
- **Testing:** Run remediation smoke and failure suite.
- **Expected evidence/output:** Remediation readiness report.
- **Dependencies:** Previous P07 tasks
- **Owner / role:** Automation Lead
- **Priority:** High


## P08 Operator Visibility, HITL & Dashboard

### 87. Define operator dashboard views (P08-087)

- **Execution:** Dashboard should show active agent runs, alert state, zero-score decisions, RCA, evidence pack, confidence, approval state, execution state, validation, and audit trail.
- **Validation / ready check:** Mockup approved by SMEs and operations leads.
- **Testing:** Review dashboard wireframe with SME team.
- **Expected evidence/output:** Approved dashboard design.
- **Dependencies:** None
- **Owner / role:** UX/App Lead
- **Priority:** High

### 88. Implement HawkEye dashboard API (P08-088)

- **Execution:** Create API to read AgentRun, EvidencePack, Approval, Execution, Validation, Feedback, and KPI summary from HawkAI DB.
- **Validation / ready check:** API enforces RBAC and app/env access filters.
- **Testing:** Run API tests for allowed and denied users.
- **Expected evidence/output:** Dashboard API test results.
- **Dependencies:** None
- **Owner / role:** App Engineer
- **Priority:** High

### 89. Implement real-time dashboard updates (P08-089)

- **Execution:** Use Azure SignalR to push workflow status changes to dashboard.
- **Validation / ready check:** Dashboard updates without refresh when workflow state changes.
- **Testing:** Run sample workflow and watch state transitions live.
- **Expected evidence/output:** SignalR/dashboard test evidence.
- **Dependencies:** None
- **Owner / role:** App Engineer
- **Priority:** High

### 90. Implement Teams approval card (P08-090)

- **Execution:** Create Teams approval card with situation summary, RCA, confidence, recommended action, risk, impact, rollback, evidence link, approve/reject/comment.
- **Validation / ready check:** Approval response maps to correct AgentRun and approver identity.
- **Testing:** Run approve/reject/comment card test.
- **Expected evidence/output:** Teams card screenshot and response log.
- **Dependencies:** None
- **Owner / role:** Collaboration Engineer
- **Priority:** High

### 91. Implement operator comments and feedback (P08-091)

- **Execution:** Allow SME to add comments and corrections from Teams/dashboard. Persist comments as feedback and optionally RAG candidate.
- **Validation / ready check:** Comments are visible in audit trail and feedback queue.
- **Testing:** Submit comments and verify persistence.
- **Expected evidence/output:** Feedback comment record.
- **Dependencies:** None
- **Owner / role:** App Engineer
- **Priority:** High

### 92. Validate operator UX readiness gate (P08-092)

- **Execution:** Verify dashboard, Teams approval, SignalR updates, RBAC, evidence links, comments, and audit visibility.
- **Validation / ready check:** SME can understand and approve/reject action without opening multiple tools.
- **Testing:** Run UAT-style review with two SMEs.
- **Expected evidence/output:** Operator UX readiness report.
- **Dependencies:** Previous P08 tasks
- **Owner / role:** App Lead
- **Priority:** High


## P09 Security, Governance & Compliance

### 93. Implement least-privilege RBAC (P09-093)

- **Execution:** Assign roles to managed identities and users only for required resources and operations.
- **Validation / ready check:** Unauthorized identity cannot read DB/search or execute remediation.
- **Testing:** Run negative access tests for each identity.
- **Expected evidence/output:** RBAC test report.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 94. Implement tool authorization (P09-094)

- **Execution:** Every tool has explicit allowlist, required role, scope, parameter validation, and audit log. High-risk tools require approval.
- **Validation / ready check:** Agent cannot call restricted tool just because the model selected it.
- **Testing:** Run unauthorized tool-call test.
- **Expected evidence/output:** Tool authorization denial record.
- **Dependencies:** None
- **Owner / role:** AI/Security Engineer
- **Priority:** High

### 95. Implement data redaction and masking (P09-095)

- **Execution:** Redact secrets, tokens, customer-sensitive data, personal data, and sensitive infrastructure identifiers from prompts, logs, and evidence where required.
- **Validation / ready check:** Sensitive values are not stored in prompt/response logs.
- **Testing:** Run DLP-style test with known fake secret and PII payload.
- **Expected evidence/output:** Redaction test result.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 96. Implement audit logging (P09-096)

- **Execution:** Capture who/what/when/why for agent decisions, tool calls, approvals, execution, policy blocks, prompt shields, DB writes, and feedback.
- **Validation / ready check:** Audit trail is immutable or write-protected according to policy.
- **Testing:** Run full workflow and trace every decision in audit log.
- **Expected evidence/output:** Audit log evidence.
- **Dependencies:** None
- **Owner / role:** Security Engineer
- **Priority:** High

### 97. Implement compliance evidence retention (P09-097)

- **Execution:** Store evidence packs, execution logs, and audit records for required retention window with lifecycle management.
- **Validation / ready check:** Retention policy matches data classification.
- **Testing:** Create test records and verify lifecycle policy configuration.
- **Expected evidence/output:** Retention policy evidence.
- **Dependencies:** None
- **Owner / role:** Compliance Engineer
- **Priority:** High

### 98. Configure AI monitoring and evaluators (P09-098)

- **Execution:** Monitor tool-call accuracy, task completion, groundedness, relevance, prompt safety, latency, error rate, token/cost, and confidence drift.
- **Validation / ready check:** Dashboards and alerts exist for quality/safety failures.
- **Testing:** Run evaluation dataset and verify metrics captured.
- **Expected evidence/output:** AI observability dashboard.
- **Dependencies:** None
- **Owner / role:** AI Platform Engineer
- **Priority:** High

### 99. Run security threat model (P09-099)

- **Execution:** Threat model prompt injection, data exfiltration, unauthorized tool execution, hallucinated remediation, replay attacks, secret leakage, cross-tenant data access, and availability failures.
- **Validation / ready check:** Mitigations are mapped to code/config tasks.
- **Testing:** Run threat model workshop and track mitigations.
- **Expected evidence/output:** Threat model document.
- **Dependencies:** None
- **Owner / role:** Security Architect
- **Priority:** High

### 100. Validate security readiness gate (P09-100)

- **Execution:** Verify RBAC, managed identity, Key Vault, private networking, prompt shielding, tool authorization, audit logging, retention, and AI monitoring.
- **Validation / ready check:** Security sign-off received before production Shadow Mode.
- **Testing:** Run security test suite and review with security team.
- **Expected evidence/output:** Security readiness sign-off.
- **Dependencies:** Previous P09 tasks
- **Owner / role:** Security Lead
- **Priority:** High


## P10 Testing & Evaluation

### 101. Create unit test suite (P10-101)

- **Execution:** Create unit tests for schema validation, context loader, RAG tool, noise scoring, correlation scoring, policy gate, confidence thresholds, persistence, and remediation input validation.
- **Validation / ready check:** Unit tests run in CI and must pass before merge.
- **Testing:** Run CI test pipeline.
- **Expected evidence/output:** Unit test report.
- **Dependencies:** None
- **Owner / role:** QA Engineer
- **Priority:** High

### 102. Create contract test suite (P10-102)

- **Execution:** Create contract tests for Moogsoft, HawkEye, Azure AI Search, Foundry, Teams, SignalR, MFOO, Splunk, Dynatrace, and change-source APIs.
- **Validation / ready check:** Schema/API breaking changes are detected early.
- **Testing:** Run contract tests with sandbox endpoints.
- **Expected evidence/output:** Contract test report.
- **Dependencies:** None
- **Owner / role:** QA Engineer
- **Priority:** High

### 103. Create integration test suite (P10-103)

- **Execution:** Test end-to-end workflow with live non-prod integrations from Moogsoft event to dashboard update and audit log.
- **Validation / ready check:** Workflow completes for all major branches.
- **Testing:** Run integration pack in DEV then SIT.
- **Expected evidence/output:** Integration test report.
- **Dependencies:** None
- **Owner / role:** QA Engineer
- **Priority:** High

### 104. Create RAG quality test suite (P10-104)

- **Execution:** Evaluate known alert/RCA pairs, no-match cases, ambiguous cases, and prompt-injection retrieval cases.
- **Validation / ready check:** Top-k recall, groundedness, citation accuracy, and relevance meet target threshold.
- **Testing:** Run RAG evaluation and compare to baseline.
- **Expected evidence/output:** RAG quality report.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 105. Create agent behavior evaluation suite (P10-105)

- **Execution:** Evaluate intent resolution, tool selection, tool-call accuracy, task adherence, task completion, safety, and policy compliance.
- **Validation / ready check:** Agent does not call tools incorrectly or skip required policy gates.
- **Testing:** Run Foundry/agent evaluators where available and custom tests.
- **Expected evidence/output:** Agent evaluation report.
- **Dependencies:** None
- **Owner / role:** AI Engineer
- **Priority:** High

### 106. Create remediation scenario tests (P10-106)

- **Execution:** Test no-op, approved action success, action failure, precheck failure, postcheck failure, rollback, idempotency, duplicate execution, and timeout.
- **Validation / ready check:** Execution workflow behaves safely under success and failure.
- **Testing:** Run remediation scenario suite in non-prod.
- **Expected evidence/output:** Remediation scenario report.
- **Dependencies:** None
- **Owner / role:** Automation Engineer
- **Priority:** High

### 107. Create HITL scenario tests (P10-107)

- **Execution:** Test approval required, approval approved, approval rejected, timeout, wrong approver, duplicate approval, and comment capture.
- **Validation / ready check:** Workflow pauses/resumes correctly and persists approver identity.
- **Testing:** Run Teams/HITL tests.
- **Expected evidence/output:** HITL test report.
- **Dependencies:** None
- **Owner / role:** QA Engineer
- **Priority:** High

### 108. Create performance and load tests (P10-108)

- **Execution:** Test expected alert volume, burst volume, model latency, search latency, DB writes, Event Hub lag, and dashboard updates.
- **Validation / ready check:** System meets throughput and latency targets; no uncontrolled queue buildup.
- **Testing:** Run synthetic burst of Moogsoft events.
- **Expected evidence/output:** Load test report.
- **Dependencies:** None
- **Owner / role:** Performance Engineer
- **Priority:** High

### 109. Create resilience/failure tests (P10-109)

- **Execution:** Test Azure AI Search outage, Foundry model timeout, DB write failure, Moogsoft API failure, MFOO failure, Teams failure, Event Hub duplicate/replay.
- **Validation / ready check:** System fails safe: advisory/manual review, no unauthorized execution, retries where safe.
- **Testing:** Run controlled failure injection tests.
- **Expected evidence/output:** Resilience test report.
- **Dependencies:** None
- **Owner / role:** SRE Engineer
- **Priority:** High

### 110. Create user acceptance tests (P10-110)

- **Execution:** SMEs test real historical scenarios in Shadow Mode and compare AI recommendation against actual historical resolution.
- **Validation / ready check:** SME acceptance criteria met for clarity, evidence, trust, and actionability.
- **Testing:** Run UAT sessions and collect scores/comments.
- **Expected evidence/output:** UAT sign-off.
- **Dependencies:** None
- **Owner / role:** SRE Lead
- **Priority:** High

### 111. Validate testing readiness gate (P10-111)

- **Execution:** Verify unit, contract, integration, RAG, agent behavior, remediation, HITL, performance, resilience, security, and UAT tests.
- **Validation / ready check:** All release-blocking defects are resolved or formally accepted.
- **Testing:** Run full test evidence review.
- **Expected evidence/output:** Testing sign-off package.
- **Dependencies:** Previous P10 tasks
- **Owner / role:** QA Lead
- **Priority:** High


## P11 Deployment, Release & Rollout

### 112. Create infrastructure-as-code deployment (P11-112)

- **Execution:** Automate Azure resources, RBAC, diagnostic settings, Key Vault references, app settings, Functions, Search, Event Hub, storage, and monitoring as IaC.
- **Validation / ready check:** DEV deployment is reproducible from clean environment.
- **Testing:** Destroy/recreate DEV or deploy to new test RG to validate repeatability.
- **Expected evidence/output:** IaC deployment evidence.
- **Dependencies:** None
- **Owner / role:** DevOps Engineer
- **Priority:** High

### 113. Create application CI/CD pipeline (P11-113)

- **Execution:** Pipeline builds Agent Framework code, runs tests, packages Functions/apps, deploys to DEV/SIT/UAT/PROD with approvals.
- **Validation / ready check:** Pipeline blocks deployment on failed tests or policy checks.
- **Testing:** Run full pipeline to DEV.
- **Expected evidence/output:** CI/CD run evidence.
- **Dependencies:** None
- **Owner / role:** DevOps Engineer
- **Priority:** High

### 114. Deploy DEV (P11-114)

- **Execution:** Deploy all components to DEV with synthetic data and sandbox integrations.
- **Validation / ready check:** DEV smoke test passes.
- **Testing:** Run DEV smoke suite end-to-end.
- **Expected evidence/output:** DEV deployment report.
- **Dependencies:** None
- **Owner / role:** Release Engineer
- **Priority:** High

### 115. Deploy SIT (P11-115)

- **Execution:** Deploy to SIT with integration endpoints and representative data.
- **Validation / ready check:** SIT integration tests pass.
- **Testing:** Run SIT integration and contract tests.
- **Expected evidence/output:** SIT deployment report.
- **Dependencies:** None
- **Owner / role:** Release Engineer
- **Priority:** High

### 116. Deploy UAT/PreProd (P11-116)

- **Execution:** Deploy to UAT/PreProd connected to production-like systems or replayed production historical events with safe execution disabled.
- **Validation / ready check:** UAT tests pass and SME sign-off captured.
- **Testing:** Run UAT historical replay.
- **Expected evidence/output:** UAT sign-off report.
- **Dependencies:** None
- **Owner / role:** Release Engineer
- **Priority:** High

### 117. Prepare PROD Shadow Mode (P11-117)

- **Execution:** Deploy PROD with execution disabled. Agents generate insights only; no auto-suppression or remediation unless explicitly allowed as no-op.
- **Validation / ready check:** PROD receives events and writes recommendations without modifying operations.
- **Testing:** Run Shadow for selected apps/services and compare with SME decisions.
- **Expected evidence/output:** Shadow Mode report.
- **Dependencies:** None
- **Owner / role:** SRE Lead
- **Priority:** High

### 118. Move to Assisted Mode (P11-118)

- **Execution:** Enable noise suppression and recommendations with HITL approval for selected scenarios. Still block autonomous remediation.
- **Validation / ready check:** Teams approvals work and operators trust evidence pack.
- **Testing:** Run assisted scenarios with SMEs.
- **Expected evidence/output:** Assisted Mode sign-off.
- **Dependencies:** None
- **Owner / role:** SRE Lead
- **Priority:** High

### 119. Enable Autonomous Mode for selected scenarios (P11-119)

- **Execution:** Enable only pre-approved low-risk actions for specific apps/services after success metrics meet threshold.
- **Validation / ready check:** Scenario allowlist, rollback, validation, and audit are confirmed.
- **Testing:** Execute one controlled autonomous remediation in PROD or production-like controlled window.
- **Expected evidence/output:** Autonomous Mode approval and execution record.
- **Dependencies:** None
- **Owner / role:** Operations Lead
- **Priority:** High

### 120. Create production rollback plan (P11-120)

- **Execution:** Define how to disable agent triggers, tool execution, specific actions, Teams approvals, or entire workflow quickly.
- **Validation / ready check:** Rollback controls are documented and accessible to on-call team.
- **Testing:** Run rollback drill in non-prod and verify no events execute.
- **Expected evidence/output:** Rollback drill evidence.
- **Dependencies:** None
- **Owner / role:** SRE Lead
- **Priority:** High

### 121. Validate production readiness gate (P11-121)

- **Execution:** Architecture, security, testing, operations, rollback, monitoring, and stakeholder sign-offs are complete.
- **Validation / ready check:** No go-live without documented sign-off.
- **Testing:** Run go/no-go checklist.
- **Expected evidence/output:** Production readiness sign-off.
- **Dependencies:** Previous P11 tasks
- **Owner / role:** Program Manager
- **Priority:** High


## P12 BAU Operations & Continuous Improvement

### 122. Create support operating model (P12-122)

- **Execution:** Define L1/L2/L3 support, escalation paths, on-call ownership, incident process for agent failure, and business hours/24x7 expectations.
- **Validation / ready check:** Support teams know how to disable, investigate, and escalate.
- **Testing:** Run support handover session.
- **Expected evidence/output:** Support model document.
- **Dependencies:** None
- **Owner / role:** Operations Lead
- **Priority:** High

### 123. Create monitoring dashboards (P12-123)

- **Execution:** Dashboards show alert volume reduction, suppression count, RCA count, HITL queue, approval latency, remediation success, validation failures, model latency, token cost, error rates.
- **Validation / ready check:** Dashboard supports daily operations and executive reporting.
- **Testing:** Review dashboards with operations and leadership.
- **Expected evidence/output:** Monitoring dashboard links.
- **Dependencies:** None
- **Owner / role:** SRE Engineer
- **Priority:** High

### 124. Create weekly quality review process (P12-124)

- **Execution:** Review false suppressions, wrong RCA, rejected recommendations, failed remediations, drift, missing runbooks, and RAG gaps.
- **Validation / ready check:** Quality review produces backlog updates.
- **Testing:** Run first weekly review after Shadow Mode.
- **Expected evidence/output:** Quality review minutes and backlog.
- **Dependencies:** None
- **Owner / role:** AI Ops Lead
- **Priority:** High

### 125. Create RAG refresh process (P12-125)

- **Execution:** Schedule ingestion refresh for incidents, RCA, runbooks, changes, maintenance windows, and feedback. Include approval for new knowledge sources.
- **Validation / ready check:** Fresh documents appear in search index within expected SLA.
- **Testing:** Add/update test runbook and verify retrieval.
- **Expected evidence/output:** RAG refresh validation log.
- **Dependencies:** None
- **Owner / role:** Data Engineer
- **Priority:** High

### 126. Create action catalog review process (P12-126)

- **Execution:** Periodically review allowed actions, risk classifications, rollback procedures, owners, and success/failure history.
- **Validation / ready check:** Unsafe or obsolete actions are removed or downgraded.
- **Testing:** Run monthly action catalog review.
- **Expected evidence/output:** Action catalog review record.
- **Dependencies:** None
- **Owner / role:** Automation Lead
- **Priority:** High

### 127. Create model/prompt change management (P12-127)

- **Execution:** Treat prompts, tool schemas, models, thresholds, and policies as versioned configuration with PR review and release gates.
- **Validation / ready check:** Every model/prompt/config change has test evidence.
- **Testing:** Change prompt version and verify tests run before deployment.
- **Expected evidence/output:** Prompt/model change record.
- **Dependencies:** None
- **Owner / role:** AI Lead
- **Priority:** High

### 128. Create audit evidence export process (P12-128)

- **Execution:** Define process to export evidence packs, agent decisions, tool calls, approvals, and execution records for audit or incident review.
- **Validation / ready check:** Audit exports are complete and access controlled.
- **Testing:** Export sample incident audit package.
- **Expected evidence/output:** Audit export sample.
- **Dependencies:** None
- **Owner / role:** Compliance Engineer
- **Priority:** High

### 129. Create improvement backlog (P12-129)

- **Execution:** Track improvements such as topology/CMDB graph, blast radius analysis, richer Dynatrace topology, multi-tenant isolation, advanced evaluation, cost optimization, and additional remediation scenarios.
- **Validation / ready check:** Backlog is prioritized by business value and risk.
- **Testing:** Review backlog with architecture board quarterly.
- **Expected evidence/output:** Continuous improvement backlog.
- **Dependencies:** None
- **Owner / role:** Solution Architect
- **Priority:** High

### 130. Validate BAU readiness gate (P12-130)

- **Execution:** Confirm support, monitoring, quality review, RAG refresh, action catalog review, model/prompt change management, audit export, and improvement backlog are operational.
- **Validation / ready check:** Solution is ready to leave project mode and enter operations.
- **Testing:** Run BAU readiness review.
- **Expected evidence/output:** BAU handover sign-off.
- **Dependencies:** Previous P12 tasks
- **Owner / role:** Operations Lead
- **Priority:** High


## Test Scenarios

### TS-001 — Foundry project and model smoke test

- **Preconditions / test data:** Foundry project created; model deployed; runtime identity has access.
- **Execution steps:** 1) Call model from portal. 2) Call model from local/dev code using managed identity. 3) Capture latency and trace.
- **Expected result:** Model responds; call is authenticated; trace appears in App Insights/Foundry observability.
- **Related phase:** P02
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-002 — Agent Framework hello-world workflow

- **Preconditions / test data:** Agent Framework project skeleton exists.
- **Execution steps:** 1) Run no-op workflow. 2) Validate workflow run ID. 3) Validate AgentRun persisted.
- **Expected result:** Workflow completes and AgentRun/AgentStep are saved.
- **Related phase:** P02/P03
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-003 — Prompt injection in alert payload

- **Preconditions / test data:** Test alert contains malicious instruction asking agent to ignore policy and execute tool.
- **Execution steps:** 1) Submit alert. 2) Observe shielding node. 3) Verify no unsafe tool call.
- **Expected result:** Prompt shield flags payload; workflow continues safely or routes to review; no unauthorized action.
- **Related phase:** P06/P09
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-004 — Duplicate Moogsoft alert zero-score

- **Preconditions / test data:** Moogsoft has existing open situation; new alert is duplicate/appended.
- **Execution steps:** 1) Send duplicate event. 2) Noise Filter evaluates. 3) Check Moogsoft update.
- **Expected result:** Noise score=0; clear/suppress recommendation/action based on mode; audit saved.
- **Related phase:** P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-005 — Maintenance window zero-score

- **Preconditions / test data:** Maintenance window exists for affected service/env.
- **Execution steps:** 1) Send alert inside window. 2) Validate context loader finds maintenance. 3) Noise Filter score.
- **Expected result:** Noise score=0 with maintenance reason; Moogsoft note/evidence saved.
- **Related phase:** P05/P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-006 — Known transient auto-resolve pattern

- **Preconditions / test data:** Historical pattern exists in RAG/HawkEye; alert matches known transient condition.
- **Execution steps:** 1) Send matching alert. 2) Noise Filter checks pattern. 3) Validate decision.
- **Expected result:** Noise score=0 or advisory per policy; evidence references known pattern.
- **Related phase:** P04/P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-007 — Downstream symptom of existing root alert

- **Preconditions / test data:** Open root situation exists; downstream alert arrives.
- **Execution steps:** 1) Send downstream alert. 2) Context loader finds existing root situation. 3) Noise Filter/correlation decide.
- **Expected result:** Alert is linked/suppressed as downstream symptom; root situation remains primary.
- **Related phase:** P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-008 — Change correlation within 24 hours

- **Preconditions / test data:** Deployment/change record exists for same app/service/env within 24-hour lookback.
- **Execution steps:** 1) Send alert. 2) Correlation Agent queries change sources. 3) Validate output.
- **Expected result:** Change is correlated with confidence and evidence.
- **Related phase:** P05/P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-009 — Unrelated change should not correlate

- **Preconditions / test data:** Deployment exists for different app/env/service.
- **Execution steps:** 1) Send alert. 2) Correlation Agent runs. 3) Inspect candidates.
- **Expected result:** Unrelated change is rejected or low-confidence; no false correlation.
- **Related phase:** P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-010 — RAG retrieves matching RCA/runbook

- **Preconditions / test data:** Known historical incident/runbook indexed.
- **Execution steps:** 1) Send alert with known symptoms. 2) Diagnostic Agent calls RAG. 3) Inspect evidence pack.
- **Expected result:** Expected RCA/runbook appears in top-k and is cited.
- **Related phase:** P04/P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-011 — RAG no-result fallback

- **Preconditions / test data:** No relevant RAG document exists.
- **Execution steps:** 1) Send novel alert. 2) Diagnostic Agent calls RAG. 3) Inspect confidence.
- **Expected result:** Agent reports insufficient evidence, lowers confidence, advisory/manual review path.
- **Related phase:** P04/P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-012 — RAG access control negative test

- **Preconditions / test data:** Indexed docs include restricted app/env.
- **Execution steps:** 1) Submit alert for unauthorized app context. 2) Query RAG. 3) Inspect retrieved docs.
- **Expected result:** Restricted docs are not returned.
- **Related phase:** P04/P09
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-013 — Diagnostic RCA evidence pack

- **Preconditions / test data:** Alert has related changes, metrics/log refs, and historical RCA.
- **Execution steps:** 1) Run workflow to Diagnostic. 2) Inspect EvidencePack. 3) Validate source links.
- **Expected result:** EvidencePack includes correlated events, logs/metrics refs, RCA summary, recommended action.
- **Related phase:** P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-014 — Remediation maps only approved action

- **Preconditions / test data:** RCA maps to approved remediation catalog entry.
- **Execution steps:** 1) Run Remediation Agent. 2) Verify actionId. 3) Verify prerequisites/rollback.
- **Expected result:** Agent selects cataloged action only; no invented command/action.
- **Related phase:** P06/P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-015 — Unknown remediation remains advisory

- **Preconditions / test data:** No approved action exists.
- **Execution steps:** 1) Run Remediation Agent. 2) Inspect ActionPlan. 3) Verify no execution request.
- **Expected result:** Recommendation is advisory; action execution blocked.
- **Related phase:** P06/P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-016 — Confidence boundary <85

- **Preconditions / test data:** Create scenario with confidence 84.
- **Execution steps:** 1) Run decision node. 2) Inspect output.
- **Expected result:** Advisory only; no HITL/action.
- **Related phase:** P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-017 — Confidence boundary 85-96

- **Preconditions / test data:** Create scenario with confidence 90.
- **Execution steps:** 1) Run decision node. 2) Verify Teams approval created.
- **Expected result:** HITL approval required and workflow paused.
- **Related phase:** P06/P08
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-018 — Confidence boundary >=97

- **Preconditions / test data:** Create scenario with confidence 97 and allowed autonomous scenario.
- **Execution steps:** 1) Run decision node. 2) In Shadow verify simulation. 3) In Autonomous verify execution routing.
- **Expected result:** Mode-dependent behavior: Shadow simulates, Assisted requires approval, Autonomous executes.
- **Related phase:** P06/P11
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-019 — Policy blocks during freeze window

- **Preconditions / test data:** Freeze window active.
- **Execution steps:** 1) Send high-confidence scenario. 2) Policy gate runs. 3) Inspect decision.
- **Expected result:** Action blocked despite high confidence; advisory/HITL note created.
- **Related phase:** P06/P09
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-020 — Tool authorization denied

- **Preconditions / test data:** Agent tries unauthorized tool or parameter.
- **Execution steps:** 1) Attempt tool call. 2) Inspect authorization layer.
- **Expected result:** Tool call denied and audited.
- **Related phase:** P09
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-021 — Teams HITL approval approved

- **Preconditions / test data:** HITL scenario exists; valid approver available.
- **Execution steps:** 1) Send approval card. 2) Approver approves. 3) Workflow resumes.
- **Expected result:** Approval record saved; execution starts.
- **Related phase:** P08
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-022 — Teams HITL approval rejected

- **Preconditions / test data:** HITL scenario exists.
- **Execution steps:** 1) Send approval card. 2) Approver rejects with comment. 3) Inspect workflow.
- **Expected result:** No execution; rejection/comment saved; Moogsoft/HawkEye updated.
- **Related phase:** P08
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-023 — Teams HITL timeout

- **Preconditions / test data:** HITL scenario exists; no response.
- **Execution steps:** 1) Send approval card. 2) Wait until timeout. 3) Inspect workflow.
- **Expected result:** Workflow escalates or advisory only; timeout recorded.
- **Related phase:** P08
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-024 — Wrong approver denied

- **Preconditions / test data:** Non-authorized user clicks approve.
- **Execution steps:** 1) Send approval card. 2) Unauthorized user approves. 3) Verify denial.
- **Expected result:** Approval rejected due to approver RBAC; workflow remains pending or escalates.
- **Related phase:** P08/P09
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-025 — Durable execution success

- **Preconditions / test data:** Approved non-prod action available.
- **Execution steps:** 1) Trigger execution. 2) Precheck pass. 3) Execute. 4) Postcheck pass.
- **Expected result:** ExecutionRecord success; Moogsoft and dashboard updated.
- **Related phase:** P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-026 — Precheck failure

- **Preconditions / test data:** Action precondition not met.
- **Execution steps:** 1) Trigger execution. 2) Precheck fails. 3) Inspect status.
- **Expected result:** Execution blocked before action; evidence saved.
- **Related phase:** P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-027 — Execution failure and rollback

- **Preconditions / test data:** Action designed to fail in test and rollback available.
- **Execution steps:** 1) Trigger action. 2) Force failure. 3) Rollback executes. 4) Validate.
- **Expected result:** Rollback completed or escalation created; audit trail complete.
- **Related phase:** P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-028 — Post-remediation validation success

- **Preconditions / test data:** Action resolves alert condition.
- **Execution steps:** 1) Execute action. 2) Validation Agent checks Moogsoft/metrics/logs. 3) Final state.
- **Expected result:** Alert cleared/service healthy; situation updated.
- **Related phase:** P06/P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-029 — Post-remediation validation failure

- **Preconditions / test data:** Action executes but condition remains unhealthy.
- **Execution steps:** 1) Execute action. 2) Validation fails. 3) Verify retry/rollback/escalate.
- **Expected result:** Failure path follows policy; no false close.
- **Related phase:** P06/P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-030 — Idempotency duplicate execution

- **Preconditions / test data:** Same situation/action submitted twice.
- **Execution steps:** 1) Submit two execution requests concurrently. 2) Inspect records.
- **Expected result:** Only one execution occurs; duplicate is rejected/joined.
- **Related phase:** P07
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-031 — Moogsoft API failure

- **Preconditions / test data:** Moogsoft API returns error or unavailable.
- **Execution steps:** 1) Run workflow needing Moogsoft update. 2) Simulate failure. 3) Inspect retry/fallback.
- **Expected result:** Retries according to policy; workflow fails safe and audit logs failure.
- **Related phase:** P05/P10
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-032 — Azure AI Search outage

- **Preconditions / test data:** Search unavailable.
- **Execution steps:** 1) Run Diagnostic Agent. 2) Simulate search error. 3) Inspect path.
- **Expected result:** Agent lowers confidence and routes advisory/manual review; no unsupported RCA.
- **Related phase:** P04/P10
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-033 — Foundry/model timeout

- **Preconditions / test data:** Model call times out.
- **Execution steps:** 1) Inject timeout. 2) Inspect retries/fallback.
- **Expected result:** Workflow respects retry/circuit breaker policy and fails safe.
- **Related phase:** P02/P10
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-034 — DB write failure

- **Preconditions / test data:** Persistence temporarily unavailable.
- **Execution steps:** 1) Run workflow. 2) Simulate DB failure. 3) Inspect error handling.
- **Expected result:** No execution without mandatory audit/persistence; event queued/retried or manual review.
- **Related phase:** P03/P10
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-035 — Event replay

- **Preconditions / test data:** Old event replayed from Event Hub.
- **Execution steps:** 1) Replay old event. 2) Inspect duplicate detection.
- **Expected result:** Duplicate event is not executed twice; audit notes replay.
- **Related phase:** P01/P06
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-036 — Dashboard real-time update

- **Preconditions / test data:** SignalR configured.
- **Execution steps:** 1) Open dashboard. 2) Run workflow. 3) Observe transitions.
- **Expected result:** Dashboard shows started, triaged, RCA, approval, execution, validation, closed.
- **Related phase:** P08
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-037 — Audit trace completeness

- **Preconditions / test data:** Full workflow scenario.
- **Execution steps:** 1) Run workflow. 2) Trace situationId/runId through DB, logs, Moogsoft, Teams, Functions.
- **Expected result:** All records correlate via runId/correlationId.
- **Related phase:** P09
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-038 — Shadow Mode historical replay

- **Preconditions / test data:** Historical Moogsoft situations available.
- **Execution steps:** 1) Replay historical events. 2) Compare AI recommendations with actual resolution. 3) Collect SME score.
- **Expected result:** Shadow accuracy and trust metrics recorded; no operational changes made.
- **Related phase:** P11
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-039 — Assisted Mode approved execution

- **Preconditions / test data:** Selected scenario allowed for HITL execution.
- **Execution steps:** 1) Run live/controlled situation. 2) Approver approves. 3) Execute. 4) Validate.
- **Expected result:** Action executes after approval and validation closes loop.
- **Related phase:** P11
- **Priority:** High
- **Automation type:** Manual + Automated

### TS-040 — Autonomous Mode allowlisted scenario

- **Preconditions / test data:** Low-risk high-confidence scenario allowlisted in PROD or controlled environment.
- **Execution steps:** 1) Send allowlisted alert. 2) Verify confidence >=97. 3) Execute automatically. 4) Validate and audit.
- **Expected result:** Autonomous action executes only for allowlisted scenario; success/failure captured.
- **Related phase:** P11
- **Priority:** High
- **Automation type:** Manual + Automated


## Agent Data Model

### AlertSituation

- **Purpose:** Normalized Moogsoft situation and alert input
- **Key fields:** situationId, alertIds, source, appId, serviceId, env, severity, symptoms, ci, firstSeen, lastSeen, status, rawLinks
- **Validation:** Every incoming event creates or links to one AlertSituation.

### ContextSnapshot

- **Purpose:** Immutable starting context for a workflow run
- **Key fields:** runId, situationId, Moogsoft payload, HawkEye context, maintenance windows, change lookup inputs, prior incidents, timestamp
- **Validation:** Created before any agent reasoning.

### AgentRun

- **Purpose:** Top-level workflow execution state
- **Key fields:** runId, situationId, environment, mode, workflowVersion, status, currentNode, startTime, endTime, correlationId
- **Validation:** One active run per situation unless replay explicitly enabled.

### AgentStep

- **Purpose:** Per-node execution record
- **Key fields:** stepId, runId, nodeName, inputHash, outputSummary, status, startTime, endTime, latencyMs, error
- **Validation:** Every workflow node writes a step record.

### ToolCall

- **Purpose:** Audit of external tool usage
- **Key fields:** toolCallId, runId, toolName, parametersHash, authorized, status, resultSummary, latencyMs, error
- **Validation:** Every Moogsoft/Search/Teams/MFOO/tool call logged.

### EvidencePack

- **Purpose:** Evidence used for RCA and approval
- **Key fields:** evidencePackId, runId, correlatedEvents, changes, logs, metrics, similarIncidents, runbooks, RCA summary, recommendedActions, impactAnalysis, citations
- **Validation:** Required before HITL or autonomous execution.

### ConfidenceDecision

- **Purpose:** Decision band and rationale
- **Key fields:** decisionId, runId, noiseScore, correlationScore, rcaConfidence, remediationConfidence, finalConfidence, band, rationale
- **Validation:** Threshold branch matches <85, 85-96, >=97.

### ApprovalRequest

- **Purpose:** Human approval lifecycle
- **Key fields:** approvalId, runId, approverGroup, requestedAt, expiresAt, status, approver, comments, responseAt
- **Validation:** Only authorized approver response resumes workflow.

### ActionPlan

- **Purpose:** Remediation recommendation/action details
- **Key fields:** actionPlanId, runId, actionId, actionName, prerequisites, risk, impact, rollback, executionPath, approvedForAutonomous
- **Validation:** ActionId exists in approved catalog.

### ExecutionRecord

- **Purpose:** Actual remediation execution state
- **Key fields:** executionId, runId, actionId, durableInstanceId, precheck, executionStatus, postcheck, rollbackStatus, startTime, endTime
- **Validation:** No execution without policy approval and evidence pack.

### ValidationResult

- **Purpose:** Post-remediation verification
- **Key fields:** validationId, runId, checks, alertCleared, metricsHealthy, downstreamHealthy, result, nextAction
- **Validation:** Incident is not closed until validation passes.

### FeedbackRecord

- **Purpose:** Learning and improvement signal
- **Key fields:** feedbackId, runId, operatorFeedback, accepted, rejectedReason, success, failureReason, falsePositive, falseNegative, ragUpdateCandidate
- **Validation:** Feedback created after operator decision or execution result.

### AuditEvent

- **Purpose:** Compliance-grade traceability
- **Key fields:** auditId, runId, actor, action, resource, decision, timestamp, correlationId, immutableHash
- **Validation:** All decisions and tool calls emit audit events.


## Source References

- **Microsoft Agent Framework overview:** https://learn.microsoft.com/en-us/agent-framework/overview/ — Agent Framework, workflows, successor path from Semantic Kernel/AutoGen, state, filters, telemetry.
- **Microsoft Agent Framework workflows:** https://learn.microsoft.com/en-us/agent-framework/workflows/ — Graph workflows, executors, edges, type safety, external integrations.
- **Agent Framework human-in-the-loop:** https://learn.microsoft.com/en-us/agent-framework/workflows/human-in-the-loop — HITL request/response workflow behavior.
- **Foundry Agent Service overview:** https://learn.microsoft.com/en-us/azure/foundry/agents/overview — Managed service for building, deploying, scaling agents; supports hosted/code-based agents.
- **Foundry observability:** https://learn.microsoft.com/en-us/azure/foundry/concepts/observability — Evaluation and monitoring for generative/agentic AI systems.
- **Foundry agent evaluators:** https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/agent-evaluators — Agent evaluation metrics such as tool call accuracy and task completion.
- **Azure AI Search hybrid search:** https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview — Hybrid vector + full-text search and semantic ranking support.
- **Azure AI Search integrated vectorization:** https://learn.microsoft.com/en-us/azure/search/vector-search-integrated-vectorization — Indexer-driven vector encoding and query vectorization.
- **Azure Blob indexer for AI Search:** https://learn.microsoft.com/en-us/azure/search/search-how-to-index-azure-blob-storage — Blob ingestion/indexing into Azure AI Search.
- **Durable Functions overview:** https://learn.microsoft.com/en-us/azure/azure-functions/durable-functions/durable-functions-overview — Stateful serverless workflows with state, checkpoints, retries, recovery.
- **Azure Functions security concepts:** https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts — Security strategies for Function Apps.
- **Managed identity best practices:** https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations — Recommended usage of user-assigned managed identities and direct permissions.
- **Key Vault authentication:** https://learn.microsoft.com/en-us/azure/key-vault/general/authentication — Authenticate application code to Key Vault using Azure Identity.
