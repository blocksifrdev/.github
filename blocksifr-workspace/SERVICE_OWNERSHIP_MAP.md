# FrontDesk Service Ownership Map

## Purpose

Maps FrontDesk platform capabilities to backend microservices. Each service owns a specific set of platform capabilities, API contracts, data models, and responsibilities.

---

## Service Architecture Overview

Core stack statement: TTP expresses trust. SCIM-RE structures execution. RAP decides authority. Execution Exchange routes protected execution. CortexTrace records proof. FrontDesk operationalizes it.

```
FrontDesk Platform Services

┌─────────────────────────────────────────────────────────────┐
│                    API Gateway / Router                      │
│              (Authentication, Rate Limiting)                 │
└─────────────────────────────────────────────────────────────┘

┌──────────────────────────┬───────────────────────────────────┐
│   Business Services      │      Governance Services          │
├──────────────────────────┼───────────────────────────────────┤
│ • Business Outcome Svc   │ • Runtime Authority Service       │
│ • Recommendation Svc     │ • Policy Engine Service           │
│ • Agent Governance Svc   │ • Identity Intelligence Svc       │
│ • Cost Intelligence Svc  │ • NHI Lifecycle Service           │
└──────────────────────────┴───────────────────────────────────┘

┌──────────────────────────┬───────────────────────────────────┐
│  Infrastructure Services │       Support Services            │
├──────────────────────────┼───────────────────────────────────┤
│ • Execution Exchange     │ • CortexTrace Receipt Service     │
│ • Cloud Governance Svc   │ • Receipt Service                 │
│ • CI/CD Governance Svc   │ • Compliance Evidence Svc         │
│ • Security Intelligence  │ • Security Intelligence Svc       │
│ • Connector Gateway      │ • ITSM / Remediation Svc          │
└──────────────────────────┴───────────────────────────────────┘

┌──────────────────────────┬───────────────────────────────────┐
│    Commercial Services   │    Deployment Services            │
├──────────────────────────┼───────────────────────────────────┤
│ • Marketplace Billing    │ • Deployment Manager              │
│ • Licensing              │ • Provisioning Service            │
└──────────────────────────┴───────────────────────────────────┘
```

---

## Service Definitions

### 1. RUNTIME AUTHORITY SERVICE

**Repo:** `runtime-authority/` (reference impl), `frontdesk-v001/services/rap-api/`

**Primary Responsibility:**
Evaluate and enforce authorization decisions before protected actions execute. Core trust-before-execution enforcement engine.

**Owned Capabilities:**
- Authorization decisions (allow/deny/throttle/step-up/escalate)
- Trust decay and trust zone mapping
- Policy constraint evaluation
- Reauthorization for step-up
- Revocation enforcement
- Rate limiting

**API Endpoints:**
```
POST /re/authorize
POST /re/reauthorize
POST /re/revoke
GET /state/identities/:id
GET /state/grants/:id
GET /state/attestations/:id
POST /utils/binding-hash
GET /healthz
```

**Data Models Owned:**
- AuthorizationRequest
- AuthorizationDecision
- DecisionTrace
- TrustZone
- PolicyConstraint
- ExecutionObligation

**Events Emitted:**
- `authorization.requested` (decision pending)
- `authorization.decided` (allow/deny/throttle/step-up/escalate)
- `authorization.revoked` (revocation applied)
- `trust.decay.applied` (trust degraded)

**Events Consumed:**
- `attestation.issued` (recharge trust)
- `policy.updated` (reload policy bundle)
- `identity.updated` (refresh identity state)

**Receipt Generation Responsibility:**
- Generate signed ExecutionReceipt for every authorization decision
- Emit receipt_id in decision response
- Provide receipt verification endpoint

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Key Vault (policy signing keys, decision key material)
- Azure Cache for Redis (policy cache, decision cache)
- Azure Event Hubs (event streaming)
- Azure Cosmos DB (decision ledger, state storage)
- Application Insights (observability)

**Data Retention:**
- Decision ledger: 12+ months (immutable)
- State snapshots: 30 days (rolling window)
- Policy versions: indefinite (audit trail)

**Current Implementation Status:**
- A: Implemented and working (prototype)
- Gap: Distributed revocation, mTLS for service-to-service
- Gap: Production-grade metrics and structured logging

**Tests Needed:**
- [ ] Authorization latency under load
- [ ] Trust decay accuracy
- [ ] Policy constraint evaluation (all combinations)
- [ ] Reauthorization flow with fresh evidence
- [ ] Revocation propagation latency
- [ ] Rate limiter accuracy
- [ ] Decision trace correctness
- [ ] Receipt verification success rate

**Related Services:**
- Policy Engine Service (policy rules)
- Identity Intelligence Service (identity state)
- NHI Lifecycle Service (workload state)
- Receipt Service (receipt storage)
- Runtime Authority Service itself (local execution)

---

### 2. POLICY ENGINE SERVICE

**Repo:** Planned (scaffold exists in `frontdesk-v001/services/policy-engine/`)

**Primary Responsibility:**
Define, version, validate, and enforce authorization policies. Central policy governance and evaluation.

**Owned Capabilities:**
- Policy rule definition (actor, resource, action, decision, constraints)
- Policy versioning and promotion
- Policy simulation / dry-run
- Trust threshold configuration (per zone)
- Rate limit and quota definition
- Approval workflow definition
- Escalation path definition
- Boundary definition (protected actions, sensitive resources)
- Policy exceptions and approvals

**API Endpoints:**
```
POST /policies
GET /policies
GET /policies/:id
PATCH /policies/:id
POST /policies/:id/promote
POST /policies/simulate
GET /policies/history
POST /policies/exceptions
GET /policies/exceptions
POST /policies/exceptions/:id/approve
```

**Data Models Owned:**
- PolicyBundle
- PolicyRule
- TrustThreshold
- RateLimit
- ApprovalWorkflow
- ProtectedAction
- ResourceClassification
- PolicyException

**Events Emitted:**
- `policy.created` (new policy bundle)
- `policy.updated` (policy rule changed)
- `policy.promoted` (policy moved to environment)
- `policy.exception.requested` (exception requested)
- `policy.exception.approved` (exception granted)

**Events Consumed:**
- `authorization.requested` (record policy evaluation)
- `policy.promoted` (flush caches in Runtime Authority)

**Receipt Generation Responsibility:**
- Record which policy version was evaluated in decision trace
- Include policy rule matching in ExecutionReceipt
- Include policy exceptions applied

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Key Vault (policy signing, version control)
- Azure Cosmos DB (policy versioning, rule storage)
- Azure Event Hubs (policy change events)
- Application Insights (observability)

**Current Implementation Status:**
- E: Missing (scaffold only)
- Critical path item

**Tests Needed:**
- [ ] Policy rule matching (all operators and conditions)
- [ ] Policy simulation vs. actual enforcement accuracy
- [ ] Policy version promotion safety
- [ ] Exception approval workflow
- [ ] Cache invalidation on policy update

**Related Services:**
- Runtime Authority Service (consumes policies)
- Recommendation Service (approves exceptions)
- Deployment Manager (promotes across environments)

---

### 3. IDENTITY INTELLIGENCE SERVICE

**Repo:** Planned (partial in `scim-re/docs`)

**Primary Responsibility:**
Human identity provisioning, discovery, risk scoring, and lifecycle management. Single source of truth for human identity state.

**Owned Capabilities:**
- User identity discovery (from Microsoft Entra ID, on-prem AD, etc.)
- User identity lifecycle (provision, modify, deprovision)
- Group and role assignment
- Identity risk scoring
- Passwordless adoption tracking
- MFA adoption tracking
- Dormant account detection
- Ghost account detection
- Privileged access monitoring
- JIT access request management
- Access certification workflow

**API Endpoints:**
```
GET /identities
GET /identities/:id
POST /identities
PATCH /identities/:id
DELETE /identities/:id
GET /identities/:id/groups
GET /identities/:id/roles
GET /identities/:id/risk-score
POST /identities/jit-access-request
GET /identities/:id/jit-access
POST /identities/access-certification
GET /identities/:id/activity
```

**Data Models Owned:**
- HumanIdentity
- IdentityAttribute
- IdentityGroup
- IdentityRole
- IdentityRiskScore
- IdentityRiskFactor
- JITAccessRequest
- AccessCertificationItem
- IdentityActivity

**Events Emitted:**
- `identity.provisioned` (new user)
- `identity.modified` (attributes changed)
- `identity.deprovisioned` (user removed)
- `identity.risk-score-updated` (risk calculated)
- `identity.jit-request-created` (JIT requested)
- `identity.access-certified` (access reviewed)

**Events Consumed:**
- `identity-source.synced` (refresh from Entra ID)
- `authorization.denied` (record as risk signal)
- `credential.exposed` (update risk score)
- `dormancy.threshold-exceeded` (flag for cleanup)

**Receipt Generation Responsibility:**
- Record identity state at time of authorization
- Include identity risk score in authorization receipt
- Track identity lifecycle state changes in audit trail

**Azure Services Used:**
- Azure Container Apps (hosting)
- Microsoft Graph API (identity discovery)
- Azure Active Directory / Entra ID (identity source)
- Azure Cosmos DB (identity state, risk scores)
- Azure Event Hubs (identity change events)
- Application Insights (observability)

**Current Implementation Status:**
- D: Documented but not implemented
- Required for pilot

**Tests Needed:**
- [ ] Identity discovery accuracy (all identity types)
- [ ] Risk score calculation
- [ ] Dormancy detection accuracy
- [ ] JIT request workflow
- [ ] Access certification completion
- [ ] Group/role sync accuracy

**Related Services:**
- Runtime Authority Service (consumes identity state)
- NHI Lifecycle Service (non-human identity counterpart)
- Security Intelligence Service (risk factors)
- Recommendation Service (JIT and certification workflow)

---

### 4. NHI LIFECYCLE SERVICE (Non-Human Identity)

**Repo:** Planned (partial in `scim-re/docs`, `frontdesk-v001/rap_runtime/`)

**Primary Responsibility:**
Service account, managed identity, and workload identity lifecycle. Covers service accounts, Azure managed identities, AWS roles, GCP service accounts.

**Owned Capabilities:**
- Workload identity discovery (service accounts, managed identities, service principals)
- Workload identity provisioning
- Workload identity modification
- Workload identity deprovisioning
- Orphaned workload identity detection
- Workload identity cost attribution
- Attestation collection for workloads
- Workload identity authorization grant lifecycle

**API Endpoints:**
```
GET /machine-identities
GET /machine-identities/:id
POST /machine-identities
PATCH /machine-identities/:id
DELETE /machine-identities/:id
GET /machine-identities/:id/attestations
POST /machine-identities/:id/attestations
GET /machine-identities/:id/cost
GET /machine-identities/:id/usage
GET /machine-identities/:id/credentials
```

**Data Models Owned:**
- WorkloadIdentity
- MachineIdentity
- Credential (service account credential, cert, key)
- Attestation (proof-of-effort, heartbeat, audit log)
- WorkloadIdentityUsage
- WorkloadIdentityCost

**Events Emitted:**
- `workload.provisioned` (new service account created)
- `workload.modified` (permissions changed)
- `workload.deprovisioned` (service account removed)
- `workload.orphaned` (unused, marked for cleanup)
- `attestation.issued` (proof collected)
- `credential.rotated` (secret rotated)
- `credential.exposed` (secret leaked)

**Events Consumed:**
- `authorization.executed` (record as attestation)
- `credential.rotation.due` (trigger rotation)
- `cost.attributed` (record machine identity cost)

**Receipt Generation Responsibility:**
- Include workload identity state in authorization receipt
- Track workload identity attestations in receipt
- Record workload credentials state at time of decision

**Azure Services Used:**
- Azure Container Apps (hosting)
- Microsoft Graph API (Azure identity discovery)
- AWS Systems Manager Parameter Store (AWS identity credentials)
- GCP Service Account API (GCP discovery)
- Azure Cosmos DB (identity state, attestations)
- Azure Key Vault (credential storage)
- Azure Event Hubs (workload events)
- Application Insights (observability)

**Current Implementation Status:**
- B/D: Partial implementation, mostly documented
- Required for pilot (MVP: Azure only)

**Tests Needed:**
- [ ] Workload identity discovery (all cloud providers)
- [ ] Orphaned identity detection accuracy
- [ ] Attestation collection and decay
- [ ] Credential rotation workflow
- [ ] Cost attribution accuracy
- [ ] Authorization gate enforcement

**Related Services:**
- Runtime Authority Service (consumes workload state)
- Identity Intelligence Service (human identity counterpart)
- Security Intelligence Service (credential risk, rotation)
- Cost Intelligence Service (cost attribution)

---

### 5. BUSINESS OUTCOME SERVICE

**Repo:** Planned (UI exists in `frontdesk-v001/services/frontdesk-ui/src/pages/RevenueDashboard.tsx`)

**Primary Responsibility:**
Track business missions, outcomes, and revenue impact from governed actions.

**Owned Capabilities:**
- Business mission definition
- Business outcome tracking (revenue generated, revenue protected)
- Outcome-to-receipt linkage
- Revenue impact calculation
- Outcome analytics and reporting

**API Endpoints:**
```
POST /missions
GET /missions
GET /missions/:id
POST /missions/:id/outcomes
GET /missions/:id/outcomes
GET /missions/:id/revenue-impact
POST /missions/:id/metrics
```

**Data Models Owned:**
- BusinessMission
- BusinessOutcome
- OutcomeMetric
- RevenueImpact

**Events Emitted:**
- `mission.created` (new mission)
- `outcome.recorded` (outcome completed)
- `revenue.generated` (positive impact)
- `revenue.protected` (risk prevented)

**Events Consumed:**
- `authorization.executed` (link to mission/outcome)
- `agent.executed` (update outcome metrics)

**Receipt Generation Responsibility:**
- Link outcomes to receipts
- Include outcome metrics in revenue reporting

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Cosmos DB (mission and outcome storage)
- Azure Event Hubs (outcome events)
- Application Insights (observability)

**Current Implementation Status:**
- C: UI exists, backend stubbed
- Needed for Workspace area

**Tests Needed:**
- [ ] Mission creation workflow
- [ ] Outcome recording accuracy
- [ ] Revenue impact calculation
- [ ] Outcome-to-receipt linking

**Related Services:**
- Agent Governance Service (agent outcome tracking)
- Receipt Service (outcome proof)
- Recommendation Service (mission recommendations)

---

### 6. AGENT GOVERNANCE SERVICE

**Repo:** Planned (UI exists in `frontdesk-v001/services/frontdesk-ui/src/pages/AgentFactory.tsx`, etc.)

**Primary Responsibility:**
AI agent and automation lifecycle, governance, and execution oversight.

**Owned Capabilities:**
- Agent registration and factory
- Agent capability definition (tools, APIs, integrations)
- Agent privilege and scope management
- Agent attestation requirements
- Agent execution status tracking
- Workflow definition and execution
- Agent performance monitoring
- Agent incident management
- Copilot plugin governance

**API Endpoints:**
```
POST /agents
GET /agents
GET /agents/:id
PATCH /agents/:id
GET /agents/:id/capabilities
POST /agents/:id/capabilities
GET /agents/:id/executions
POST /agents/:id/execute
GET /agents/:id/metrics
POST /workflows
GET /workflows/:id
POST /workflows/:id/execute
GET /workflows/:id/stages
POST /workflows/:id/stages/:stage_id/execute
```

**Data Models Owned:**
- Agent
- AgentCapability
- AgentAuthorityProfile
- AgentExecution
- Workflow
- WorkflowStage
- WorkflowDecision
- AgentMetric
- AgentIncident

**Events Emitted:**
- `agent.registered` (new agent created)
- `agent.modified` (capabilities changed)
- `agent.execution.started` (agent started)
- `agent.execution.completed` (agent finished)
- `agent.execution.failed` (agent error)
- `workflow.created` (new workflow)
- `workflow.stage.started` (stage began)
- `workflow.stage.completed` (stage finished)
- `workflow.incident.detected` (error/anomaly)

**Events Consumed:**
- `authorization.decided` (record decision for agent)
- `authorization.stepup.required` (pause agent execution)
- `policy.updated` (refresh agent policy)

**Receipt Generation Responsibility:**
- Generate receipt for each agent execution
- Include agent privilege/scope in receipt
- Track workflow stage decisions in receipts

**Azure Services Used:**
- Azure Container Apps (hosting, agent execution)
- Azure Functions (serverless agent execution)
- Azure AI Foundry (agent deployment)
- Azure Cosmos DB (agent state, execution history)
- Azure Event Hubs (execution events)
- Application Insights (observability)

**Current Implementation Status:**
- C: UI scaffolded, backend stubbed
- Critical for Agent & Automation Center

**Tests Needed:**
- [ ] Agent factory workflow
- [ ] Capability definition and enforcement
- [ ] Workflow stage execution
- [ ] Per-stage authorization
- [ ] Incident detection and escalation

**Related Services:**
- Runtime Authority Service (agent execution gate)
- Policy Engine Service (agent policy enforcement)
- NHI Lifecycle Service (agent identity)
- Recommendation Service (approvals for step-up)
- Receipt Service (execution proof)

---

### 7. RECEIPT SERVICE

**Repo:** `runtime-authority/src/receipts/`, `frontdesk-v001/services/receipt-verifier/`

**Primary Responsibility:**
Generate, store, verify, and export signed execution receipts. Immutable proof ledger.

**Owned Capabilities:**
- Receipt generation and signing
- Receipt storage (hot ledger)
- Receipt retrieval and filtering
- Receipt verification (signature, chain integrity)
- Receipt archival (cold storage)
- Receipt export (PDF, JSON, CSV)
- Proof chain verification

**API Endpoints:**
```
POST /receipts (create receipt - internal)
GET /receipts
GET /receipts/:id
POST /receipts/:id/verify
GET /receipts/:id/chain
POST /receipts/export
GET /receipts/archive
```

**Data Models Owned:**
- ExecutionReceipt
- ReceiptContent (decision, actor, resource, action, proof)
- ProofChain (hash chain for tamper detection)
- ReceiptSignature

**Events Emitted:**
- `receipt.issued` (receipt created and signed)
- `receipt.verified` (proof chain verified)
- `receipt.exported` (evidence exported)
- `receipt.archived` (moved to cold storage)

**Events Consumed:**
- `authorization.decided` (receipt should be created)
- `policy.updated` (policy version for receipt)
- `identity.changed` (identity state for receipt)

**Receipt Generation Responsibility:**
- This service IS the receipt generation responsibility
- Generate all receipts in FrontDesk platform
- Implement immutability, chaining, and verification

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Managed HSM (receipt signing key material, FIPS 140-2)
- Azure Cosmos DB (hot receipt ledger)
- Azure Archive Storage (cold ledger, long-term retention)
- Azure Event Hubs (receipt events)
- Application Insights (observability)

**Data Retention:**
- Hot storage (Cosmos DB): 30-90 days (fast access)
- Archive storage: 7+ years (regulatory minimum)
- Backup: geographic redundancy for disaster recovery

**Current Implementation Status:**
- A: Implemented and working (prototype)
- Gap: HSM integration for production hardening
- Gap: Archive storage integration
- Gap: Multi-signature support (split custody)

**Tests Needed:**
- [ ] Receipt generation accuracy
- [ ] Signature verification
- [ ] Chain integrity detection (tampering)
- [ ] Archival workflow
- [ ] Export format accuracy (PDF, JSON, CSV)
- [ ] Long-term storage recovery

**Related Services:**
- Runtime Authority Service (receipt source)
- Compliance Evidence Service (evidence export)
- All services (receipt consumers)

---

### 8. COMPLIANCE EVIDENCE SERVICE

**Repo:** Planned (UI exists in `frontdesk-v001/services/frontdesk-ui/src/pages/Compliance.tsx`, etc.)

**Primary Responsibility:**
Map receipts to compliance frameworks, generate compliance reports, and manage evidence export for audits.

**Owned Capabilities:**
- Framework mapping (SOC 2, ISO 27001, HIPAA, SOX, GDPR, EU AI Act, FFIEC, CMMC, NIST 800-171)
- Compliance control definition
- Evidence collection and mapping
- Compliance status calculation
- Compliance reporting (by framework, by control)
- Audit report generation
- Evidence retention policy management
- Audit trail long-term archival

**API Endpoints:**
```
GET /frameworks
GET /frameworks/:id
GET /frameworks/:id/controls
POST /frameworks/:id/controls/:control_id/map-evidence
GET /frameworks/:id/compliance-status
POST /frameworks/:id/report
GET /frameworks/:id/report/:id
POST /compliance-audit
GET /audit-reports
POST /evidence/export
GET /evidence/archive
```

**Data Models Owned:**
- ComplianceFramework
- ComplianceControl
- ControlMapping (control to receipt evidence)
- ComplianceStatus
- ComplianceReport
- AuditReport
- EvidenceExportJob
- RetentionPolicy

**Events Emitted:**
- `evidence.mapped` (receipt mapped to control)
- `compliance.status.updated` (compliance changed)
- `compliance.report.generated` (new report)
- `audit.report.completed` (audit finished)
- `evidence.exported` (evidence delivered)

**Events Consumed:**
- `receipt.issued` (candidate for framework mapping)
- `policy.updated` (policy version for audit)
- `authorization.decided` (record in audit trail)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Consumes receipts from Receipt Service
- Maps receipts to compliance evidence
- Include in compliance reports and exports

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Cosmos DB (framework definitions, mappings)
- Azure Archive Storage (long-term audit evidence)
- Azure Blob Storage (report and export storage)
- Azure Event Hubs (compliance events)
- Application Insights (observability)

**Current Implementation Status:**
- D: UI exists, backend not implemented
- Critical for GA and enterprise sales

**Tests Needed:**
- [ ] Framework coverage calculation
- [ ] Control mapping accuracy
- [ ] Compliance report generation
- [ ] Evidence export completeness
- [ ] Audit trail integrity

**Related Services:**
- Receipt Service (evidence source)
- Runtime Authority Service (decision source)
- ITSM / Remediation Service (audit trail)

---

### 9. SECURITY INTELLIGENCE SERVICE

**Repo:** Planned (UI exists in verifiedtrust-nova)

**Primary Responsibility:**
Credential risk detection, threat analysis, anomaly detection, and trust graph management.

**Owned Capabilities:**
- Secret and credential scanning
- Credential rotation tracking
- Credential risk scoring
- Privilege escalation detection
- Behavioral anomaly detection
- Trust graph construction and visualization
- Attack path analysis
- Identity threat wall management

**API Endpoints:**
```
POST /scan/secrets
GET /scan-results
GET /credentials/:id/risk
GET /credentials/:id/rotation-schedule
POST /anomalies/detect
GET /anomalies
GET /trust-graph
POST /trust-graph/analyze-paths
GET /attack-paths
POST /threat-wall/add-identity
GET /threat-wall/entries
```

**Data Models Owned:**
- SecretScan
- ExposedSecret
- CredentialRisk
- RotationSchedule
- Anomaly
- TrustNode
- TrustEdge
- AttackPath
- ThreatWallEntry

**Events Emitted:**
- `secret.exposed` (credential leak detected)
- `credential.risk.updated` (risk recalculated)
- `anomaly.detected` (unusual behavior)
- `trust.degraded` (trust score lowered)
- `attack-path.discovered` (new exploitation path)
- `threat-wall.triggered` (high-risk identity flagged)

**Events Consumed:**
- `authorization.denied` (potential anomaly signal)
- `identity.modified` (update trust graph)
- `credential.rotated` (reduce risk)
- `authorization.executed` (update trust edges)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Provides security signals for authorization decisions
- Records security findings in audit trail

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Purview (credential scanning)
- Microsoft Sentinel (SIEM integration, anomaly detection)
- Microsoft Defender for Cloud (threat detection)
- Azure Cosmos DB (trust graph, anomalies)
- Azure Event Hubs (security events)
- Application Insights (observability)

**Current Implementation Status:**
- D: UI exists, backend not implemented
- Needed for Security Intelligence area

**Tests Needed:**
- [ ] Secret detection accuracy and false positive rate
- [ ] Credential risk scoring
- [ ] Anomaly detection sensitivity and specificity
- [ ] Trust graph construction accuracy
- [ ] Attack path discovery completeness
- [ ] Threat wall enforcement

**Related Services:**
- NHI Lifecycle Service (credential state)
- Runtime Authority Service (decision impact on trust)
- Policy Engine Service (threat wall enforcement)
- Identity Intelligence Service (identity risk factors)

---

### 10. COST INTELLIGENCE SERVICE

**Repo:** Planned (UI exists in verifiedtrust-nova)

**Primary Responsibility:**
Azure cost integration, cost attribution, and optimization recommendations.

**Owned Capabilities:**
- Azure cost fetching (Consumption API)
- Cloud cost by service/resource group/tag
- Cloud cost attribution (by identity, by agent, by mission)
- Machine identity cost attribution
- Cost anomaly detection
- Rightsize recommendations
- Idle resource detection
- Commitment coverage analysis
- Cost forecasting
- Unit economics tracking

**API Endpoints:**
```
GET /costs
GET /costs/by-service
GET /costs/by-tag
GET /costs/by-identity
GET /costs/:id/forecast
POST /costs/detect-anomalies
GET /recommendations/rightsize
GET /recommendations/idle-resources
GET /recommendations/commitment-coverage
```

**Data Models Owned:**
- CostData
- CostAttribution
- CostAnomaly
- OptimizationRecommendation
- CostForecast
- UnitMetric

**Events Emitted:**
- `cost.calculated` (daily/monthly cost)
- `cost.attributed` (cost assigned to identity/agent)
- `anomaly.detected` (cost spike)
- `recommendation.issued` (optimization opportunity)
- `forecast.updated` (cost projection)

**Events Consumed:**
- `authorization.executed` (attribute cost to actor)
- `agent.executed` (attribute cost to agent)
- `resource.provisioned` (add to cost calculation)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Provides cost impact signals for authorization decisions
- Cost data attached to business outcome receipts

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Cost Management API (Consumption API for cost data)
- Azure Cosmos DB (cost cache, attribution rules)
- Azure Machine Learning (anomaly detection, forecasting)
- Azure Event Hubs (cost events)
- Application Insights (observability)

**Current Implementation Status:**
- D: UI only, backend not implemented
- Required for Azure Marketplace ISV review

**Tests Needed:**
- [ ] Cost data accuracy vs. Azure portal
- [ ] Cost attribution to identities/agents
- [ ] Forecast accuracy
- [ ] Anomaly detection sensitivity
- [ ] Recommendation accuracy and savings tracking

**Related Services:**
- Cloud Governance Service (resource inventory)
- NHI Lifecycle Service (machine identity cost)
- Business Outcome Service (revenue/cost ratio)
- Marketplace Billing Service (chargeback billing)

---

### 11. CLOUD GOVERNANCE SERVICE

**Repo:** Planned (partial in `ttp-protocol/apps/`)

**Primary Responsibility:**
Azure and multi-cloud resource discovery, validation, and governance.

**Owned Capabilities:**
- Azure resource discovery and inventory
- AWS resource discovery (multi-cloud)
- GCP resource discovery (multi-cloud)
- Landing zone validation (IaC, Terraform, Bicep)
- Network topology visualization
- Resource dependency mapping
- Resource classification (risk, sensitivity)
- Orphaned resource detection
- Cloud resource details and metrics

**API Endpoints:**
```
GET /resources
GET /resources/:id
GET /resources/by-type
GET /resources/orphaned
POST /landing-zones/validate
GET /landing-zones/:id
GET /resources/:id/dependencies
GET /resources/:id/metrics
POST /resources/classify
```

**Data Models Owned:**
- AzureResource
- CloudResource (AWS, GCP)
- ResourceMetric
- ResourceDependency
- ResourceClassification
- LandingZone
- LZPolicy
- NetworkTopology

**Events Emitted:**
- `resource.discovered` (new resource detected)
- `resource.orphaned` (unused resource flagged)
- `resource.deleted` (resource removed)
- `landing-zone.validated` (LZ scan completed)
- `policy.violation.detected` (non-compliant resource)

**Events Consumed:**
- `authorization.requested` (resource in decision)
- `cost.calculated` (cost for resource)
- `policy.updated` (re-validate resources)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Provides resource state in authorization decision trace
- Resource governance status in compliance reports

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Resource Manager API (resource discovery)
- AWS CloudFormation / SDK (AWS discovery)
- GCP Resource Manager API (GCP discovery)
- Azure Cosmos DB (resource cache, classifications)
- Azure Policy (policy evaluation)
- Azure Event Hubs (resource events)
- Application Insights (observability)

**Current Implementation Status:**
- D: Partially documented, not implemented
- Required for Cloud & CI/CD area

**Tests Needed:**
- [ ] Resource discovery accuracy (all cloud types)
- [ ] Orphaned resource detection accuracy
- [ ] Landing zone validation accuracy
- [ ] Dependency mapping completeness
- [ ] Multi-cloud resource reconciliation

**Related Services:**
- CI/CD Governance Service (infrastructure code validation)
- Policy Engine Service (resource policy enforcement)
- Cost Intelligence Service (resource costs)
- Security Intelligence Service (resource risk)

---

### 12. CI/CD GOVERNANCE SERVICE

**Repo:** Planned (demo in `ttp-protocol/apps/github-action-gate-demo/`)

**Primary Responsibility:**
CI/CD pipeline authorization, deployment governance, and infrastructure-as-code validation.

**Owned Capabilities:**
- GitHub Actions governance and gating
- Azure DevOps pipeline governance and gating
- Protected deployment stage enforcement
- Terraform and Bicep validation
- Deployment approval workflow
- Pipeline simulation
- Pipeline audit trail

**API Endpoints:**
```
POST /ci-cd/authorize-pipeline-step
GET /ci-cd/pipelines
GET /ci-cd/pipelines/:id
POST /ci-cd/deployments/approve
GET /ci-cd/deployments/:id
POST /ci-cd/validate-iac
GET /ci-cd/audit-trail
```

**Data Models Owned:**
- Pipeline
- PipelineRun
- DeploymentApproval
- DeploymentAudit
- IaCValidation

**Events Emitted:**
- `pipeline.step.requested` (CI/CD step asking for authorization)
- `pipeline.step.authorized` (step approved to execute)
- `pipeline.step.denied` (step blocked)
- `deployment.approved` (deployment authorized)
- `deployment.executed` (deployment completed)
- `iac.validated` (Terraform/Bicep scan completed)

**Events Consumed:**
- `authorization.decided` (record deployment decision)
- `policy.updated` (re-evaluate pipeline policies)

**Receipt Generation Responsibility:**
- Generate receipt for each pipeline authorization decision
- Record in deployment audit trail
- Link deployment to infrastructure change receipt

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure DevOps (pipeline integration)
- GitHub (GitHub Actions integration)
- Azure Policy as Code (IaC validation)
- Azure Event Hubs (pipeline events)
- Application Insights (observability)

**Current Implementation Status:**
- B: Demo exists for GitHub Actions
- D: Azure DevOps integration planned
- Required for Cloud & CI/CD area and pilot

**Tests Needed:**
- [ ] GitHub Actions gate integration
- [ ] Azure DevOps gate integration
- [ ] Terraform validation accuracy
- [ ] Bicep validation accuracy
- [ ] Deployment approval workflow
- [ ] Audit trail completeness

**Related Services:**
- Runtime Authority Service (deployment gate)
- Policy Engine Service (pipeline policies)
- Cloud Governance Service (IaC resources)
- Receipt Service (deployment proof)

---

### 13. RECOMMENDATION SERVICE

**Repo:** Planned (UI for step-up queue, approvals exists)

**Primary Responsibility:**
Route approvals and recommendations to operators and approvers.

**Owned Capabilities:**
- Step-up approval queue management
- Approval workflow routing
- Approval SLA tracking
- Recommendation delivery
- Action prioritization

**API Endpoints:**
```
GET /approvals/pending
GET /approvals/pending/:id
POST /approvals/:id/approve
POST /approvals/:id/deny
GET /approvals/history
POST /recommendations
GET /recommendations
```

**Data Models Owned:**
- ApprovalQueue
- Approval
- ApprovalHistory
- Recommendation
- ApprovalSLA

**Events Emitted:**
- `approval.created` (new approval needed)
- `approval.assigned` (routed to approver)
- `approval.approved` (approved)
- `approval.denied` (denied)
- `approval.sla.breached` (SLA missed)

**Events Consumed:**
- `authorization.stepup.required` (create approval)
- `policy.exception.requested` (create approval)
- `authorization.approved` (close approval)

**Receipt Generation Responsibility:**
- Record approver identity in receipt
- Include approval reason in receipt
- Link approval to reauthorization receipt

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Cosmos DB (approval state)
- Azure Event Hubs (approval events)
- Application Insights (observability)

**Current Implementation Status:**
- C: UI scaffolded, backend partially implemented
- Needed for Workspace area

**Tests Needed:**
- [ ] Approval routing accuracy
- [ ] SLA calculation and alerts
- [ ] Reauthorization after approval
- [ ] Approval history tracking

**Related Services:**
- Runtime Authority Service (reauthorization)
- Agent Governance Service (approval for agent actions)
- ITSM / Remediation Service (ticket sync)

---

### 14. ITSM / REMEDIATION SERVICE

**Repo:** Planned

**Primary Responsibility:**
ITSM integration (ServiceNow, Jira), ticket creation, and automated remediation tracking.

**Owned Capabilities:**
- ITSM system integration (ServiceNow, Jira, etc.)
- Ticket creation and sync
- Remediation workflow triggering
- Incident tracking and status
- Status page
- Support ticket management

**API Endpoints:**
```
POST /tickets/create
GET /tickets
GET /tickets/:id
POST /tickets/:id/sync
POST /remediation/trigger
GET /remediation/status
GET /incidents
POST /incidents/create
```

**Data Models Owned:**
- TicketIntegration
- Ticket
- Remediation
- Incident
- SupportTicket

**Events Emitted:**
- `ticket.created` (new ticket)
- `ticket.synced` (bidirectional sync)
- `incident.created` (new incident)
- `remediation.triggered` (fix started)
- `remediation.completed` (fix finished)

**Events Consumed:**
- `finding.detected` (create ticket/incident)
- `escalation.triggered` (create ticket)
- `anomaly.detected` (create incident)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Records remediation status in audit trail
- Links tickets to authorization decisions

**Azure Services Used:**
- Azure Container Apps (hosting)
- ServiceNow API (ITSM integration)
- Azure Cosmos DB (ticket state)
- Azure Event Hubs (ticket events)
- Application Insights (observability)

**Current Implementation Status:**
- D: Not implemented
- Required for Operations area

**Tests Needed:**
- [ ] ServiceNow ticket creation and sync
- [ ] Jira ticket creation and sync
- [ ] Bidirectional sync accuracy
- [ ] Remediation triggering
- [ ] Status page updates

**Related Services:**
- Security Intelligence Service (findings → tickets)
- Recommendation Service (approval → ticket)
- Receipt Service (audit trail)

---

### 15. CONNECTOR GATEWAY

**Repo:** `frontdesk-v001/services/connector-gateway/`

**Primary Responsibility:**
Enforce runtime authorization at the point of execution. Validate execution tokens and block unauthorized actions.

**Owned Capabilities:**
- Execution token validation
- Constraint enforcement (throttle, scope, temporal)
- Unauthorized action blocking
- Obligation enforcement (logging, approval records)
- Connector integration (Zoho, TalentGenius, Salesforce, etc.)
- Connector authentication proxy

**API Endpoints:**
```
POST /execute (intercept action)
GET /connector-config/:name
POST /connector-config/:name (setup connector)
GET /token/validate
```

**Data Models Owned:**
- ExecutionToken
- ConnectorConfig
- ConnectorAuth

**Events Emitted:**
- `action.executed` (action passed authorization)
- `action.blocked` (action denied)
- `constraint.applied` (throttle/scope enforced)
- `obligation.recorded` (logged/approved)

**Events Consumed:**
- `authorization.decided` (embed decision in token)
- `revocation.triggered` (block revoked actors)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Provides execution confirmation for receipt
- Records constraint application details

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure API Management (gateway)
- Azure Key Vault (token validation keys)
- Azure Event Hubs (execution events)
- Application Insights (observability)

**Current Implementation Status:**
- C: Prototype scaffolded
- Gap: Production hardening, scaling
- Gap: Connector integrations (only scaffolded for Zoho, TalentGenius)

**Tests Needed:**
- [ ] Token validation accuracy
- [ ] Constraint enforcement (all types)
- [ ] Obligation recording
- [ ] High-throughput action blocking
- [ ] Connector integration accuracy

**Related Services:**
- Runtime Authority Service (token source)
- Policy Engine Service (constraint enforcement rules)
- Marketplace Connector Gateway (connector integrations)

---

### 16. MARKETPLACE CONNECTOR GATEWAY

**Repo:** Planned

**Primary Responsibility:**
Package and manage third-party connectors (SaaS integrations, agent packs, cloud providers).

**Owned Capabilities:**
- Connector registry and marketplace
- Connector packaging and versioning
- Connector installation and configuration
- Agent packs
- Connector authentication proxy
- Connector testing and diagnostics

**API Endpoints:**
```
GET /marketplace/connectors
GET /marketplace/connectors/:id
POST /marketplace/install/:id
GET /marketplace/installed
GET /marketplace/agent-packs
POST /marketplace/agent-packs/install
```

**Data Models Owned:**
- ConnectorManifest
- ConnectorPackage
- ConnectorInstallation
- AgentPackManifest
- AgentPackInstallation

**Events Emitted:**
- `connector.installed` (connector enabled)
- `connector.upgraded` (new version)
- `connector.uninstalled` (removed)
- `agent-pack.installed` (agents deployed)

**Events Consumed:**
- `tenant.created` (initialize connectors)
- `policy.updated` (re-configure connectors)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Records connector changes in audit trail
- Provides connector version in execution receipt

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Blob Storage (connector packages)
- Azure Cosmos DB (connector registry, installations)
- Azure Event Hubs (connector events)
- Application Insights (observability)

**Current Implementation Status:**
- D: Partially documented, not implemented
- Required for Connector Marketplace area

**Tests Needed:**
- [ ] Connector package integrity
- [ ] Installation workflow
- [ ] Connector upgrade/rollback
- [ ] Agent pack deployment
- [ ] Connector compatibility checking

**Related Services:**
- Connector Gateway (runtime connector enforcement)
- Marketplace Billing Service (entitlements)
- Agent Governance Service (agent packs)

---

### 17. MARKETPLACE BILLING SERVICE

**Repo:** Planned

**Primary Responsibility:**
Subscription, usage metering, invoicing, and commercial entitlements.

**Owned Capabilities:**
- Tenant subscription lifecycle
- Plan management and upgrades
- Usage metering (decisions/month, agents, connectors)
- Invoice generation and payment
- Seat management
- Entitlement checking (feature access)
- Marketplace publishing (Azure Marketplace, ISV readiness)

**API Endpoints:**
```
POST /subscriptions
GET /subscriptions/:tenant_id
PATCH /subscriptions/:tenant_id
GET /invoices
GET /usage
POST /entitlement/check
```

**Data Models Owned:**
- Subscription
- Plan
- Invoice
- UsageMetric
- Entitlement
- MarketplaceOffer

**Events Emitted:**
- `subscription.created` (new tenant)
- `subscription.upgraded` (plan change)
- `invoice.generated` (monthly billing)
- `usage.recorded` (meter usage)

**Events Consumed:**
- `authorization.decided` (meter decision)
- `agent.executed` (meter execution)
- `connector.configured` (meter connector usage)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Records subscription and entitlement state in receipts
- Usage data in compliance reports

**Azure Services Used:**
- Azure Container Apps (hosting)
- Azure Cosmos DB (subscription state)
- Stripe or Azure Billing (payment processing)
- Azure Event Hubs (billing events)
- Azure Marketplace (ISV publishing)
- Application Insights (observability)

**Current Implementation Status:**
- E: Not implemented
- Critical path for GA and commercial launch

**Tests Needed:**
- [ ] Subscription creation and upgrades
- [ ] Usage metering accuracy
- [ ] Invoice accuracy
- [ ] Entitlement checking
- [ ] Payment processing
- [ ] Azure Marketplace integration

**Related Services**:
- Deployment Manager (deployment entitlement)
- All services (metering dependencies)

---

### 18. DEPLOYMENT MANAGER

**Repo:** Planned (partial in `frontdesk-v001/ops/`)

**Primary Responsibility:**
Deployment orchestration, provisioning, and upgrade management. Supports SaaS, customer Azure, on-prem, and managed service deployment models.

**Owned Capabilities:**
- SaaS deployment orchestration
- Customer Azure subscription provisioning (Bicep)
- On-prem / sovereign deployment
- Managed service deployment
- Multi-region deployment
- Service upgrades and rollbacks
- Backup and disaster recovery
- Certificate and secret management

**API Endpoints:**
```
POST /deployments/provision
GET /deployments
GET /deployments/:id
POST /deployments/:id/upgrade
POST /deployments/:id/rollback
GET /deployments/:id/status
```

**Data Models Owned:**
- Deployment
- DeploymentConfig
- DeploymentVersion
- DeploymentStatus
- UpgradeJob

**Events Emitted:**
- `deployment.provisioned` (new deployment)
- `deployment.configured` (config applied)
- `deployment.upgraded` (version updated)
- `deployment.health.changed` (status update)

**Events Consumed:**
- `subscription.created` (provision new deployment)
- `subscription.upgraded` (scale deployment)

**Receipt Generation Responsibility:**
- No direct receipt generation
- Records deployment configuration in audit trail
- Deployment version in all receipts

**Azure Services Used:**
- Azure Container Apps (SaaS deployment)
- Azure Bicep (customer Azure provisioning)
- Azure Resource Manager (resource deployment)
- Azure Key Vault (deployment secrets)
- Azure Monitor (deployment health)
- Application Insights (observability)

**Current Implementation Status:**
- D/E: Partial scaffolding, not implemented
- Critical for GA and marketplace readiness

**Tests Needed:**
- [ ] SaaS deployment provisioning
- [ ] Customer Azure provisioning (Bicep)
- [ ] On-prem deployment packaging
- [ ] Service upgrade workflow
- [ ] Backup and recovery
- [ ] Multi-region failover

**Related Services**:
- Marketplace Billing Service (deployment entitlement)
- All services (deployment targets)

---

## Service Dependencies Graph

```
┌─────────────────────────────────────────────────────────────────┐
│                   Business and Governance Layer                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Business Outcome Service ──────→ Recommendation Service         │
│         ↑                               ↑                        │
│         │                               │                        │
│  Agent Governance Service ──→ Runtime Authority Service          │
│         ↑                     ↑         ↑         ↑              │
│         │                     │         │         │              │
│         │               Policy Engine   │         │              │
│         │                    ↑          │    Identity Intel Svc   │
│         │                    │          ↓         ↓              │
│         │                    └──→ Receipt Service ←──            │
│         │                         ↑        ↑                     │
│         │                         │        │                     │
│  NHI Lifecycle Service ───────────┘        └─ Compliance Svc     │
│         ↑                                        ↑                │
│         └──────────────────────────────────────┘                │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              Infrastructure and Intelligence Layer                │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Cloud Governance Service ─────→ Cost Intelligence Service       │
│         ↑                               ↑                        │
│         │                               │                        │
│  CI/CD Governance Service ──→ Security Intelligence Service      │
│         ↑                     ↑         ↑                        │
│         │                     │         │                        │
│  Connector Gateway ────→ Connector Marketplace Gateway           │
│         ↑                     ↑                                  │
│         └─────────────────────┘                                  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              Support and Commercial Layer                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ITSM / Remediation Service ─→ Marketplace Billing Service       │
│         ↑                            ↑         ↑                 │
│         │                            │         │                 │
│  Deployment Manager ───────────────┘          │                  │
│         ↑                                      │                  │
│         └──────────────────────────────────────┘                 │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Service Communication Patterns

### Synchronous (Request-Response)
- Runtime Authority Service ← Policy Engine Service (policy lookup)
- Runtime Authority Service ← Identity Intelligence Service (identity state)
- Runtime Authority Service ← NHI Lifecycle Service (workload state)
- Connector Gateway ← Runtime Authority Service (token validation)
- Compliance Service ← Receipt Service (evidence lookup)

### Asynchronous (Event Streams)
- All services → Azure Event Hubs (domain events)
- All services ← Azure Event Hubs (subscribe to changes)

### Cache Patterns
- Runtime Authority Service: Cache policies (invalidate on policy.updated)
- Runtime Authority Service: Cache identity state (TTL 5min)
- Runtime Authority Service: Cache trust scores (TTL 1min)
- Cloud Governance Service: Cache resource inventory (TTL 1hr)

---

## Data Ownership and Consistency

| Data | Owned By | Consumers | Consistency Model |
|---|---|---|---|
| Policy rules | Policy Engine | Runtime Authority, Cloud Governance | Strong (event-driven invalidation) |
| Identity state | Identity Intelligence | Runtime Authority, Compliance | Eventual (hourly sync from Entra ID) |
| Workload state | NHI Lifecycle | Runtime Authority, Cost Intelligence | Strong (on change) |
| Receipts | Receipt Service | All services, Compliance, Cost Intelligence | Immutable (write-once) |
| Business outcomes | Business Outcome Service | Recommendation, Cost Intelligence | Strong (on write) |
| Executions | Connector Gateway, Agent Governance | Receipt, Compliance, Cost Intelligence | Immutable (append-only) |

---

## API Gateway Pattern

All FrontDesk services sit behind a central API Gateway (Azure API Management):
- Authentication (Entra ID bearer tokens, service identity)
- Rate limiting (per tenant, per identity)
- Request routing (service discovery)
- Request/response transformation
- CORS and security headers

---

## Service Deployment Targets

| Service | Container Apps | Functions | Kubernetes | On-Prem |
|---|---|---|---|---|
| Runtime Authority | ✓ (primary) | ✗ (latency) | ✓ (optional) | ✓ |
| Policy Engine | ✓ | ✗ | ✓ (optional) | ✓ |
| Receipt | ✓ | ✗ (state) | ✓ (optional) | ✓ |
| Identity Intelligence | ✓ | ✗ (long-running) | ✓ (optional) | ✓ |
| Agent Governance | ✓ | ✓ (serverless agents) | ✓ | ✓ |
| Cloud Governance | ✓ | ✓ (polling) | ✓ (optional) | Limited |
| Compliance Evidence | ✓ | ✓ (batch jobs) | ✓ (optional) | ✓ |
| Cost Intelligence | ✓ | ✓ (polling) | ✓ (optional) | Limited |
| Connector Gateway | ✓ (edge) | ✗ | ✓ (edge) | ✓ |

---

## Service Scaling and SLA Requirements

| Service | RPS Target | P99 Latency | Availability | Partitioning |
|---|---|---|---|---|
| Runtime Authority | 10K | <50ms | 99.99% | By tenant (shard) |
| Policy Engine | 1K | <100ms | 99.9% | By tenant |
| Receipt | 1K | <50ms | 99.99% | By date (time-series) |
| Identity Intelligence | 100 | <200ms | 99.5% | By tenant |
| Agent Governance | 100 | <500ms | 99.5% | By tenant |
| Compliance Evidence | 50 | <1s | 99.5% | By tenant |
| Cost Intelligence | 50 | <2s | 99% | By tenant |
| Connector Gateway | 5K | <100ms | 99.99% | By tenant |

---

## Next Steps for Engineering Team

1. **Implement Runtime Authority Service** ✓ (done)
2. **Implement Receipt Service** ✓ (done, hardening needed)
3. **Implement Policy Engine Service** (P0)
4. **Implement Identity Intelligence Service** (P0)
5. **Implement NHI Lifecycle Service** (P0)
6. **Implement Agent Governance Service** (P1)
7. **Implement Business Outcome Service** (P1)
8. **Implement CI/CD Governance Service** (P1)
9. **Implement Cloud Governance Service** (P2)
10. **Implement remaining services** (P2/P3)

---

End of Service Ownership Map
