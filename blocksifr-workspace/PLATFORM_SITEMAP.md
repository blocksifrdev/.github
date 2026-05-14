# FrontDesk Platform Sitemap

## Executive Overview

FrontDesk is organized around **customer control objectives**, not internal protocol abstractions. Customers navigate through these sections to control revenue, agents, identities, cloud actions, costs, and compliance evidence.

```
FrontDesk Platform
├── Workspace (What's happening now?)
├── Control (How do I configure policies?)
├── Agents & Automation (What agents/workflows exist?)
├── Identity Governance (Who/what has access?)
├── Cloud & CI/CD (What infrastructure changes?)
├── Cost & Revenue (What's the business impact?)
├── Compliance & Evidence (Where's the proof?)
├── Security Intelligence (What are the threats?)
├── Operations (What needs attention?)
├── Connector Marketplace (What systems connect?)
└── Admin & Billing (How do I manage the platform?)
```

---

## 1. FRONTDESK WORKSPACE

### Purpose
Real-time command center for operators and business users. Shows what's happening now, what needs attention, and what's pending human decision.

### Audience
- **Business operators**: daily work orchestration
- **Approval reviewers**: pending decisions
- **Executive sponsors**: business impact metrics

### Key Pages

#### Overview / Command Center
- **Purpose**: At-a-glance platform health and daily activity
- **Shows**: 
  - Governed agents running now
  - Decisions made today (count by decision type)
  - Pending step-up approvals (count, urgency)
  - Execution receipts generated
  - Trust posture snapshot
- **Actions**: 
  - View decision details
  - Drill into receipt details
  - Navigate to pending approvals
- **Backend Dependency**: 
  - Runtime Authority Service (decisions today)
  - Recommendation Service (pending approvals)
  - Receipt Service (receipt count)
  - Agent Governance Service (active agents)
- **Data Models**: 
  - Decision (decision, reason, timestamp, actor, trust score)
  - Receipt (receipt_id, actor, resource, action)
  - StepUpQueue (approval_id, actor, summary, risk, created_at)
  - IdentityTrustSnapshot (identity_id, trust_zone, attestations_fresh)

#### Revenue Impact Dashboard
- **Purpose**: Track business value created and protected by FrontDesk
- **Shows**:
  - Revenue generated today
  - Revenue protected from risk
  - Revenue pending approval
  - Approvals pending (count, by urgency)
  - Receipts generated
  - Agent ROI
- **Actions**:
  - Click to mission details
  - View approval queue
  - Filter by agent/outcome type
- **Backend Dependency**:
  - Business Outcome Service (revenue tracking)
  - Recommendation Service (approvals pending)
  - Agent Governance Service (agent ROI)
- **Data Models**:
  - RevenueMission (mission_id, name, target_revenue, revenue_generated, revenue_protected)
  - BusinessOutcome (outcome_id, mission_id, action, revenue_impact, timestamp)
  - ApprovalPending (approval_id, mission_id, actor, summary)

#### Step-Up / Approval Queue
- **Purpose**: Manage sensitive actions requiring human decision or additional verification
- **Shows**:
  - Pending approvals (by risk level, age, actor)
  - Step-up challenges (MFA, re-attestation, escalation)
  - Approval history (recent decisions)
  - Approver load (by role)
- **Actions**:
  - Approve action
  - Deny action
  - Request more information
  - Escalate to senior reviewer
  - View receipt evidence
- **Backend Dependency**:
  - Recommendation Service (approval queue)
  - Runtime Authority Service (re-authorization)
  - Security Intelligence Service (additional verification)
  - Receipt Service (proof chain)
- **Data Models**:
  - StepUpQueue (approval_id, receipt_id, actor, action, risk_zone, created_at, approvers)
  - ApprovalDecision (approval_id, approver, decision, reason, timestamp)
  - ChallengePath (challenge_type, requirement, metadata)

#### Active Agents and Workflows
- **Purpose**: Real-time view of agent and workflow execution
- **Shows**:
  - Running agents (by provider, status, mission)
  - Workflow stages (in-progress, completed, failed)
  - Agent resource consumption
  - Error rate by agent
  - Live execution traces
- **Actions**:
  - Pause agent
  - Kill workflow
  - View execution logs
  - View receipt chain
- **Backend Dependency**:
  - Agent Governance Service (agent status)
  - Runtime Authority Service (execution decision trace)
  - Receipt Service (execution history)
  - Operations service (real-time metrics)
- **Data Models**:
  - AgentExecution (execution_id, agent_id, workflow_id, status, started_at, ended_at)
  - WorkflowStage (stage_id, workflow_id, stage_name, status, duration_ms)

#### Business Outcomes and Recent History
- **Purpose**: See what actions have completed and their business impact
- **Shows**:
  - Recent completed missions
  - Business outcomes (new revenue, risk prevented, cost saved)
  - Outcome by agent
  - Outcome by connector/system
  - Trend over time
- **Actions**:
  - View outcome detail
  - View backing receipt
  - Export outcome evidence
- **Backend Dependency**:
  - Business Outcome Service (outcome tracking)
  - Agent Governance Service (agent mapping)
  - Connector Gateway (system mapping)
  - Receipt Service (outcome evidence)
- **Data Models**:
  - BusinessOutcome (outcome_id, mission_id, action, metric, value, timestamp, receipt_id)
  - OutcomeEvidence (outcome_id, receipt_id, proof_chain, status)

---

## 2. FRONTDESK CONTROL

### Purpose
Administrative surface for policy, authority, risk, and compliance configuration. Platform governance layer accessible to architects, security, and operations teams.

### Audience
- **Security architects**: policy and risk boundary design
- **Compliance officers**: governance trace, audit controls
- **Platform engineers**: service configuration, tenant settings
- **DevOps / SRE**: deployment modes, connector wiring

### Key Pages

#### Policy Engine
- **Purpose**: Define and test authorization policies before production
- **Shows**:
  - Active policy bundle (version, status, last updated)
  - Policy rules (actor, resource, action, constraints)
  - Trust thresholds (per zone: active, degraded, warning, critical)
  - Rate limits and quotas
  - Escalation paths
  - Policy preview/simulation
- **Actions**:
  - Edit policy rules
  - Test policy against scenarios
  - Promote policy to environment
  - View policy history
  - Set policy exceptions
  - Roll back policy
- **Backend Dependency**:
  - Policy Engine Service (policy evaluation)
  - Runtime Authority Service (policy testing)
  - Recommendation Service (exception tracking)
- **Data Models**:
  - PolicyBundle (bundle_id, version, created_at, promoted_at, status)
  - PolicyRule (rule_id, actor_type, resource_class, action, decision_type, constraints)
  - TrustZoneThreshold (zone_id, min_score, max_score, default_decision)
  - RateLimitPolicy (resource, limit_per_minute, exception_actors)

#### Authority Configuration
- **Purpose**: Define authority grants, attestation requirements, and approval paths
- **Shows**:
  - Current authority grants (by actor, resource, scope, expiry)
  - Attestation types required (by resource)
  - Required attestation freshness
  - Approval roles and workflow
  - Escalation reviewers
  - Exception approvers
- **Actions**:
  - Create/edit authority grant
  - Set attestation requirements
  - Configure approval workflow
  - Add/remove approver roles
  - View grant audit trail
- **Backend Dependency**:
  - Identity Intelligence Service (grant lifecycle)
  - NHI Lifecycle Service (workload grants)
  - Recommendation Service (workflow state)
  - Receipt Service (grant audit)
- **Data Models**:
  - AuthorityGrant (grant_id, subject_id, resource_class, scope, constraints, expires_at, issuer)
  - AttestationRequirement (resource_class, attestation_type, freshness_minutes, required)
  - ApprovalWorkflow (workflow_id, decision_type, approver_roles, escalation_path, sla_minutes)

#### Boundary Configuration
- **Purpose**: Define protected actions, sensitive resources, and risk zones
- **Shows**:
  - Protected action definitions (action, required_decision, proof_requirement)
  - Sensitive resources (by classification, risk zone)
  - High-risk actors and systems
  - Degraded trust zones (duration, recovery path)
  - Compliance boundaries (by framework)
- **Actions**:
  - Add protected action
  - Classify resource
  - Mark actor as high-risk
  - Trigger trust decay override
  - Configure compliance boundary
- **Backend Dependency**:
  - Policy Engine Service (action classification)
  - Security Intelligence Service (risk classification)
  - Compliance Evidence Service (framework mapping)
  - Runtime Authority Service (decision override)
- **Data Models**:
  - ProtectedAction (action_id, resource_class, action_name, required_decision_type, receipt_requirement)
  - ResourceClassification (resource_id, class, risk_zone, compliance_frameworks)
  - ActorRiskFlag (actor_id, risk_level, reason, set_by, timestamp)

#### Tenant and Connector Settings
- **Purpose**: Configure multi-tenant isolation, connector authentication, and system integration
- **Shows**:
  - Tenant configuration (ID, name, isolation level, features enabled)
  - Connected systems (Zoho, TalentGenius, GitHub, Azure DevOps, etc.)
  - Connector authentication status
  - Data sync frequency
  - Audit trail access level
- **Actions**:
  - Create/edit tenant
  - Add connector
  - Configure connector authentication
  - Set data retention policy
  - Test connector connectivity
  - View connector logs
- **Backend Dependency**:
  - Connector Gateway (connector state)
  - Marketplace Billing Service (tenant entitlements)
  - Receipt Service (audit trail access)
- **Data Models**:
  - Tenant (tenant_id, name, created_at, features_enabled, isolation_level)
  - Connector (connector_id, tenant_id, system_name, auth_status, last_sync, error_log)

#### Execution History and Governance Trace
- **Purpose**: Audit and forensic examination of all decisions, approvals, and state changes
- **Shows**:
  - Execution ledger (actor, action, decision, timestamp, receipt_id)
  - Decision trace (policy evaluated, attestations checked, constraints applied)
  - Approval chain (who approved, when, rationale)
  - Policy changes (version, who changed, what changed)
  - Receipt verification status
- **Actions**:
  - Filter by actor/resource/action/decision
  - Export ledger to CSV/JSON
  - Verify receipt chain
  - View decision detail
  - Drill into approval history
- **Backend Dependency**:
  - Receipt Service (ledger source)
  - Runtime Authority Service (decision trace)
  - Recommendation Service (approval history)
  - Compliance Evidence Service (export)
- **Data Models**:
  - ExecutionLedgerEntry (entry_id, actor_id, action, decision, timestamp, receipt_id, policy_version)
  - DecisionTrace (decision_id, policy_rules_applied, attestations_checked, constraints, final_decision)
  - ApprovalHistory (approval_id, approver_id, decision, reason, timestamp)

#### Runtime Diagnostics
- **Purpose**: Troubleshoot runtime authorization issues and service health
- **Shows**:
  - Authorization latency (p50/p95/p99)
  - Decision distribution (% by decision type)
  - Constrained permit rate
  - Escalation turnaround time (SLA vs actual)
  - Receipt verification success rate
  - Fail-closed deny count
  - Service health (endpoints, cache, storage)
- **Actions**:
  - Run test authorization
  - Clear policy cache
  - Verify receipt chain
  - View service logs
  - Check dependency health
- **Backend Dependency**:
  - Runtime Authority Service (metrics)
  - Receipt Service (verification)
  - Operations service (diagnostics)
- **Data Models**:
  - ServiceMetric (metric_id, metric_name, timestamp, value, unit)
  - DiagnosticAlert (alert_id, service, severity, message, timestamp)

---

## 3. AGENT & AUTOMATION CENTER

### Purpose
Central hub for AI agent and workflow lifecycle, governance, and execution oversight. For engineers, operators, and security teams managing agentic work.

### Audience
- **AI engineers**: agent creation and testing
- **Automation engineers**: workflow orchestration
- **Security architects**: agent privilege and guardrail design
- **Operators**: agent performance and incident management

### Key Pages

#### Agent Factory
- **Purpose**: Create new governed agents with built-in authority and proof requirements
- **Shows**:
  - Agent creation wizard (step-by-step)
  - Agent templates (CI/CD, MCP, Copilot, API, Compliance, Custom)
  - Wizard steps: Purpose → Identity → Tools → Authority → Trust → Attestations → Step-Up Rules → Deployment → Test → Export
  - Created agents (by template, status, created_at)
- **Actions**:
  - Start new agent
  - Choose template
  - Fill in wizard
  - Test authorization
  - Export to deployment
- **Backend Dependency**:
  - Agent Governance Service (agent lifecycle)
  - NHI Lifecycle Service (agent identity)
  - Policy Engine Service (authority definition)
  - Runtime Authority Service (authorization test)
- **Data Models**:
  - Agent (agent_id, name, template, identity_id, created_at, status)
  - AgentCapability (capability_id, agent_id, tool_name, scope, constraints)
  - AgentAuthorityProfile (profile_id, agent_id, resource_classes, required_attestations, escalation_rules)

#### Agent Governance Dashboard
- **Purpose**: Monitor active agents and their governed execution
- **Shows**:
  - Deployed agents (by provider, status, uptime)
  - Agent execution rate (actions/minute)
  - Agent error rate and top errors
  - Authorization decision distribution (% allow/deny/step-up/throttle/escalate)
  - Resource consumption by agent
  - Incidents by agent
- **Actions**:
  - Pause agent execution
  - View agent logs
  - View agent receipts
  - Drill into incident
  - Force reauthorization
- **Backend Dependency**:
  - Agent Governance Service (agent status)
  - Runtime Authority Service (decision metrics)
  - Receipt Service (execution history)
  - Operations service (resource metrics)
- **Data Models**:
  - AgentDeployment (deployment_id, agent_id, platform, status, uptime_percent)
  - AgentMetric (metric_id, agent_id, timestamp, actions_count, error_count, avg_latency_ms)
  - AgentIncident (incident_id, agent_id, error_type, severity, timestamp)

#### Agent Privilege Manager
- **Purpose**: Fine-grained control over agent permissions and guardrails
- **Shows**:
  - Agent permissions matrix (agent, resource_class, action, granted/denied)
  - Scope and field restrictions
  - Temporal constraints (time windows, rate limits)
  - Guardrail rules (message content, output filtering)
  - Escalation thresholds (risk triggers)
- **Actions**:
  - Grant/revoke permission
  - Add scope constraint
  - Add temporal constraint
  - Configure guardrail
  - Set escalation trigger
- **Backend Dependency**:
  - Policy Engine Service (permission enforcement)
  - Agent Governance Service (agent privilege state)
  - Security Intelligence Service (guardrail evaluation)
- **Data Models**:
  - AgentPermission (permission_id, agent_id, resource_class, action, decision, constraints)
  - GuardrailRule (rule_id, agent_id, rule_type, pattern, action)
  - TemporalConstraint (constraint_id, agent_id, start_hour, end_hour, days_of_week)

#### Workflow Execution and History
- **Purpose**: Build, execute, and troubleshoot multi-step workflows with per-step authorization
- **Shows**:
  - Workflow templates (by category)
  - Running workflows (status, current_stage, duration)
  - Workflow history (completed, failed, by date)
  - Stage execution timeline (duration per stage, decision per stage)
  - Stage decisions (which were approved/denied/escalated)
  - Per-stage receipts
- **Actions**:
  - Start workflow
  - Pause/resume workflow
  - Force stage reauthorization
  - View stage logs
  - View receipts for stage
- **Backend Dependency**:
  - Agent Governance Service (workflow execution)
  - Runtime Authority Service (per-stage authorization)
  - Receipt Service (stage proof)
- **Data Models**:
  - Workflow (workflow_id, template_id, created_at, status, started_at, completed_at)
  - WorkflowStage (stage_id, workflow_id, stage_name, status, started_at, ended_at, receipt_id)
  - WorkflowDecision (decision_id, workflow_id, stage_id, decision, receipt_id)

#### Copilot and Microsoft Foundry Integration
- **Purpose**: Govern Microsoft Copilot actions and Azure AI Foundry agent deployments
- **Shows**:
  - Copilot interception rules (plugin/skill, decision rule, guardrail)
  - Foundry agent deployments (status, version, test/prod)
  - Copilot action audit (user, action, decision, timestamp)
- **Actions**:
  - Add Copilot interception rule
  - Deploy to Azure AI Foundry
  - View Copilot action history
- **Backend Dependency**:
  - Agent Governance Service (agent hosting)
  - Runtime Authority Service (Copilot action gate)
  - Receipt Service (Copilot audit trail)
- **Data Models**:
  - CopilotInterceptionRule (rule_id, plugin_name, action_pattern, decision_policy)
  - FoundryDeployment (deployment_id, agent_id, foundry_workspace, version, environment)

---

## 4. IDENTITY GOVERNANCE

### Purpose
Comprehensive view and control of human and non-human (machine) identity lifecycle, risk, and access. For security, compliance, and operations teams.

### Audience
- **Identity architects**: identity lifecycle design
- **Security operations**: ongoing identity management
- **Compliance officers**: access governance and certification
- **Cloud operators**: machine identity and service principal governance

### Key Pages

#### Identity Overview
- **Purpose**: Snapshot of identity posture across human and non-human domains
- **Shows**:
  - Total identities (human, service accounts, managed identities)
  - Identities by trust zone (active, degraded, warning, critical)
  - High-risk identities (count, by risk reason)
  - Dormant/ghost accounts (count, age)
  - Passwordless adoption %
  - MFA adoption %
  - Suspicious activity (anomaly detections today)
- **Actions**:
  - Drill into identity detail
  - View identity timeline
  - Review risk signals
  - Trigger remediation
- **Backend Dependency**:
  - Identity Intelligence Service (identity inventory)
  - Security Intelligence Service (risk scoring)
  - NHI Lifecycle Service (machine identity state)
- **Data Models**:
  - Identity (identity_id, type, display_name, created_at, last_activity_at)
  - IdentityRiskScore (identity_id, score_0_to_100, risk_level, risk_factors)
  - IdentityTrustZone (identity_id, zone, attestations_fresh, decay_applied_at)

#### Identity Details and Timeline
- **Purpose**: Deep view of single identity, risk signals, and activity history
- **Shows**:
  - Identity attributes (name, type, created, modified, groups/roles)
  - Trust and risk details (trust_zone, risk_score, risk_factors, attestations_fresh)
  - Access (groups, roles, grants, JIT access)
  - Activity timeline (logins, actions, approvals, denials)
  - Remediation status (if flagged)
  - Access certification status
- **Actions**:
  - View/edit group membership
  - View/edit role assignment
  - View/edit authority grants
  - Disable identity
  - Trigger JIT access
  - Request access certification
  - View attestation details
- **Backend Dependency**:
  - Identity Intelligence Service (identity state)
  - NHI Lifecycle Service (machine identity detail)
  - Security Intelligence Service (risk detail)
  - Runtime Authority Service (access audit trail)
  - Receipt Service (decision history)
- **Data Models**:
  - IdentityDetail (identity_id, attributes, groups, roles, grants, jit_status)
  - IdentityActivity (activity_id, identity_id, activity_type, timestamp, resource, decision)
  - IdentityRiskFactor (factor_id, identity_id, factor_name, severity, detected_at)

#### Human Identity Lifecycle
- **Purpose**: Manage human identity provisioning, modification, and deprovisioning
- **Shows**:
  - New hires (to provision, in progress, completed)
  - Active users (by department, by location)
  - Dormant users (inactive > 90 days, with removal date)
  - Departed users (to deactivate, in progress, completed)
  - Access change requests (pending approval, approved, denied)
- **Actions**:
  - Provision new user
  - Modify user access
  - Deactivate user
  - Request access
  - Approve access change
  - View provisioning status
- **Backend Dependency**:
  - Identity Intelligence Service (user inventory)
  - Recommendation Service (access requests)
  - Compliance Evidence Service (deprovisioning audit)
  - Receipt Service (change audit trail)
- **Data Models**:
  - HumanIdentity (identity_id, name, email, department, manager, created_at)
  - AccessRequest (request_id, identity_id, resource_class, requested_at, expires_at, approvers)
  - DeprovisioningTask (task_id, identity_id, systems_to_deactivate, status, created_at)

#### Machine Identity Lifecycle (Service Accounts, Managed Identities)
- **Purpose**: Discover, govern, and audit non-human identity state and lifecycle
- **Shows**:
  - Service accounts (by system, credential status, usage)
  - Managed identities (Azure, AWS, GCP, by subscription)
  - Orphaned identities (unattached, not used, removal candidate)
  - Ghost accounts (disabled in source, still active in FrontDesk)
  - Credential rotation status (on-schedule, overdue)
  - Machine identity costs
- **Actions**:
  - View machine identity detail
  - Trigger credential rotation
  - Disable machine identity
  - Mark as orphaned
  - View cost attribution
  - View usage timeline
- **Backend Dependency**:
  - NHI Lifecycle Service (machine identity state)
  - Identity Intelligence Service (discovery)
  - Security Intelligence Service (credential risk)
  - Cost Intelligence Service (cost attribution)
  - Receipt Service (lifecycle audit)
- **Data Models**:
  - MachineIdentity (identity_id, type, name, created_at, last_activity_at, cost_per_month)
  - CredentialState (credential_id, machine_id, type, created_at, rotated_at, expires_at, status)
  - MachineIdentityUsage (usage_id, machine_id, day, actions_count, resources_accessed)

#### Identity Risk Scoring and Anomalies
- **Purpose**: Identify high-risk identities and anomalous activity
- **Shows**:
  - Risk score distribution (% by risk_level)
  - Top risk factors (privilege, credential age, dormancy, etc.)
  - Anomalies detected today (behavior change, unusual access, etc.)
  - Identities flagged for escalation
  - Risk trend (30-day view)
- **Actions**:
  - Review risk detail
  - Adjust risk threshold
  - Trigger remediation
  - Approve access override
  - View supporting evidence
- **Backend Dependency**:
  - Security Intelligence Service (anomaly detection)
  - Identity Intelligence Service (identity risk)
  - Recommendation Service (remediation workflow)
- **Data Models**:
  - IdentityRiskScore (identity_id, score, timestamp, factors)
  - Anomaly (anomaly_id, identity_id, anomaly_type, severity, evidence, timestamp)

#### JIT (Just-In-Time) Access Analysis
- **Purpose**: Manage temporary elevated access and track usage
- **Shows**:
  - JIT access requests (pending, approved, active, expired)
  - Active JIT sessions (by identity, resource, duration, end_time)
  - JIT approval SLA (on-time, overdue)
  - JIT usage audit (who requested, what accessed, when)
- **Actions**:
  - Request JIT access
  - Approve JIT request
  - Extend JIT session
  - View JIT usage logs
  - Audit JIT actions taken
- **Backend Dependency**:
  - Identity Intelligence Service (JIT request state)
  - Recommendation Service (approval workflow)
  - Runtime Authority Service (JIT gate enforcement)
  - Receipt Service (JIT audit trail)
- **Data Models**:
  - JITAccessRequest (request_id, identity_id, resource, start_time, end_time, approver, status)
  - JITSession (session_id, request_id, started_at, ended_at, actions_count)
  - JITAudit (audit_id, session_id, action, timestamp, resource, result)

#### Access Certification
- **Purpose**: Periodic review and certification of access rights
- **Shows**:
  - Active certifications (by reviewer, due_date, progress)
  - Certification items (identity, access_right, certifier, status)
  - Certification history (by identity, by reviewer)
  - Access removals from certification (who removed, when)
- **Actions**:
  - Start access certification
  - Certify access (approve/deny/request_removal)
  - View certification detail
  - Export certification report
  - Track removal follow-up
- **Backend Dependency**:
  - Identity Intelligence Service (access to certify)
  - Recommendation Service (certification workflow)
  - Compliance Evidence Service (certification evidence)
  - Receipt Service (certification audit trail)
- **Data Models**:
  - AccessCertification (cert_id, identity_id, access_items, certifier, due_date, status)
  - CertificationItem (item_id, cert_id, access_right, certifier, decision, decided_at)
  - CertificationEvidence (cert_id, export_format, generated_at, download_url)

---

## 5. CLOUD & CI/CD GOVERNANCE

### Purpose
Visibility and control over cloud infrastructure, CI/CD pipelines, and deployment governance. For platform engineers, DevOps, security architects.

### Audience
- **Cloud architects**: multi-cloud governance design
- **DevOps / SRE**: pipeline and deployment control
- **Security architects**: infrastructure security boundaries
- **Compliance officers**: deployment governance and audit

### Key Pages

#### Azure Resource Discovery and Details
- **Purpose**: Inventory and governance of Azure resources
- **Shows**:
  - Resource summary (count by type, by resource group, by subscription)
  - Resource list (filterable by type, tag, location, cost, risk)
  - Resource details (properties, managed identities, role assignments, tags, cost, metrics)
  - Resource dependencies (related resources)
  - Unattached/orphaned resources (disks, NICs, IPs)
  - Resource costs (by resource, trend, forecast)
- **Actions**:
  - Filter and search resources
  - View resource detail
  - Edit tags
  - View cost
  - Mark for deletion
  - View metrics and alerts
  - Drill into cost attribution
- **Backend Dependency**:
  - Cloud Governance Service (resource discovery)
  - Cost Intelligence Service (cost data)
  - Security Intelligence Service (resource risk)
- **Data Models**:
  - AzureResource (resource_id, type, name, location, resource_group, subscription, created_at, tags, cost_per_month)
  - ResourceMetric (resource_id, metric_name, timestamp, value, unit)
  - ResourceDependency (source_resource_id, target_resource_id, dependency_type)

#### Multi-Cloud Identity Discovery
- **Purpose**: Unified view of identities across AWS, GCP, Azure
- **Shows**:
  - Identities by cloud provider (AWS IAM users/roles/service accounts, GCP service accounts, Azure identities)
  - Cross-cloud identity mapping (who maps to whom)
  - Multi-cloud identity risks
  - Unused identities by cloud
  - Credential status by cloud
  - Multi-cloud privilege analysis
- **Actions**:
  - View identity detail
  - Compare across clouds
  - Trigger cleanup
  - View credential risk
- **Backend Dependency**:
  - Cloud Governance Service (identity discovery)
  - Security Intelligence Service (credential risk)
- **Data Models**:
  - MultiCloudIdentity (identity_id, cloud_provider, identity_type, name, created_at, last_activity_at)
  - IdentityMapping (local_id, aws_id, gcp_id, azure_id)

#### Landing Zone and Network Topology
- **Purpose**: Validate and govern landing zone configurations across clouds
- **Shows**:
  - Landing zones (by cloud, environment, status, validation results)
  - Network topology (VNets, subnets, NSGs, firewalls, peering)
  - Landing zone policy status (compliance, non-compliance, exceptions)
  - Multi-cloud LZ alignment (hub-spoke, vWAN, etc.)
- **Actions**:
  - Validate landing zone
  - View policy compliance
  - Request exception
  - View audit trail
  - Export topology
- **Backend Dependency**:
  - Cloud Governance Service (LZ validation)
  - Policy Engine Service (policy compliance)
  - Compliance Evidence Service (validation audit)
- **Data Models**:
  - LandingZone (lz_id, cloud_provider, name, environment, policies_applied, last_validated_at, validation_status)
  - LZPolicy (policy_id, lz_id, policy_name, expected_config, actual_config, compliant)

#### CI/CD Pipeline Governance
- **Purpose**: Control and audit CI/CD pipelines and deployments
- **Shows**:
  - Pipelines (by repository, branch, provider, status)
  - Pipeline runs (executed, pending approval, blocked, failed)
  - Protected deployment stages (by pipeline, stage, approval requirement, current_approvals)
  - Deployment approval queue (pending, by stage, by SLA status)
  - Deployment history (by pipeline, by environment, by date)
  - Pipeline policy compliance (Terraform/Bicep validation, secret scanning, etc.)
- **Actions**:
  - Approve deployment
  - Deny deployment
  - View pipeline logs
  - View deployed resources
  - Force reauthorization
  - View deployment receipt
- **Backend Dependency**:
  - CI/CD Governance Service (pipeline state)
  - Runtime Authority Service (deployment gate)
  - Cloud Governance Service (Terraform/Bicep validation)
  - Receipt Service (deployment audit)
- **Data Models**:
  - Pipeline (pipeline_id, repo_url, provider, name, status)
  - PipelineRun (run_id, pipeline_id, branch, triggered_at, status, commit_sha)
  - DeploymentApproval (approval_id, run_id, stage, approver_roles, approvers, decision, timestamp)

#### Policy Engine for Infrastructure
- **Purpose**: Define and test infrastructure policies (Terraform, Bicep, cloud resources)
- **Shows**:
  - Active policies (by environment, last updated)
  - Policy rules (resource type, constraint, enforcement level)
  - Policy simulation (test against sample resource)
  - Policy violations (resources not compliant, by policy)
  - Policy exceptions (approved non-compliance)
- **Actions**:
  - Create/edit policy
  - Simulate policy
  - Promote policy
  - View violations
  - Request exception
  - Approve exception
- **Backend Dependency**:
  - Policy Engine Service (policy evaluation)
  - Cloud Governance Service (resource evaluation)
  - Recommendation Service (exception workflow)
- **Data Models**:
  - InfrastructurePolicy (policy_id, name, resource_type, constraints, enforcement_level, created_at)
  - PolicyViolation (violation_id, policy_id, resource_id, severity, detected_at, exempted)
  - PolicyException (exception_id, policy_id, resource_id, approver, reason, approved_until)

#### Cloud Optimization Recommendations
- **Purpose**: Identify cloud cost and performance optimization opportunities
- **Shows**:
  - Rightsizing recommendations (VMs, databases, storage)
  - Idle resource candidates (unused for 30+ days)
  - Reserved Instance opportunities
  - Commitment coverage (RIs, SavingsPlans)
  - Forecast impact (cost savings, capacity gains)
- **Actions**:
  - View recommendation detail
  - Estimate savings
  - Apply recommendation
  - Dismiss recommendation
  - Schedule review
- **Backend Dependency**:
  - Cloud Governance Service (resource usage)
  - Cost Intelligence Service (cost optimization)
- **Data Models**:
  - OptimizationRecommendation (rec_id, resource_id, rec_type, estimated_savings, effort_level, priority)

---

## 6. COST & REVENUE INTELLIGENCE

### Purpose
FinOps and business value dashboard combining cloud cost, revenue impact, and resource utilization. For finance, operations, and executive teams.

### Audience
- **CFO / Finance**: cost governance, chargeback, forecasting
- **CRO / Revenue ops**: revenue impact, business value
- **Operations**: cost optimization, resource efficiency
- **Cloud architects**: cost attribution, optimization strategy

### Key Pages

#### Cloud Cost Analysis
- **Purpose**: Azure cost data with identity and resource attribution
- **Shows**:
  - Total cloud spend (current month, trend, forecast)
  - Cost by service (compute, storage, networking, etc.)
  - Cost by resource group and subscription
  - Cost by tag (cost allocation)
  - Top cost drivers
  - Cost anomalies (spike detection)
  - Cost by machine identity (non-human identity cost)
- **Actions**:
  - Filter by date range, service, tag, resource group
  - Export cost data
  - View resource detail
  - View identity cost attribution
  - Set cost alert
- **Backend Dependency**:
  - Cost Intelligence Service (Azure cost API)
  - Cloud Governance Service (resource state)
  - Identity Intelligence Service (identity cost mapping)
- **Data Models**:
  - CostData (date, service, resource_group, subscription, cost)
  - CostAnomalies (anomaly_id, date, service, variance_percent, severity)
  - IdentityCost (identity_id, machine_id, cost_per_month, resources_managed)

#### Machine Identity Cost Attribution
- **Purpose**: Track cloud costs attributable to service accounts and managed identities
- **Shows**:
  - Cost by machine identity (service accounts, managed identities)
  - Machine identity resource usage (resources managed, actions per month)
  - Machine identity cost trend
  - Unused machine identity candidates for cleanup
  - Cost per machine identity unit economics
- **Actions**:
  - View machine identity cost detail
  - View resources managed by identity
  - Trigger cleanup
  - View cost forecast
- **Backend Dependency**:
  - Cost Intelligence Service (identity cost calculation)
  - NHI Lifecycle Service (machine identity state)
  - Cloud Governance Service (resource mapping)
- **Data Models**:
  - MachineIdentityCost (identity_id, month, cost, resources_count, actions_count)

#### Revenue Impact Tracking
- **Purpose**: Business value created and protected by FrontDesk governance
- **Shows**:
  - Revenue generated (by agent, by workflow, by mission)
  - Revenue protected from risk (by control type, by risk prevented)
  - Revenue pending approval (age, by approver)
  - Revenue blocked by policy (by policy rule, by actor)
  - Revenue ROI metrics (revenue per approval action, per control decision)
  - Revenue trend (30-day view)
- **Actions**:
  - Drill into revenue source
  - View backing receipts
  - Filter by agent/mission
  - Export revenue report
- **Backend Dependency**:
  - Business Outcome Service (revenue tracking)
  - Agent Governance Service (agent mapping)
  - Receipt Service (backing evidence)
- **Data Models**:
  - RevenueOutcome (outcome_id, mission_id, action, revenue_value, outcome_date)
  - RevenueProtection (protection_id, risk_type, revenue_protected, control_applied, prevented_date)

#### Budget Governance and Alerts
- **Purpose**: Set and enforce spend budgets
- **Shows**:
  - Budget by service/resource group
  - Budget vs. actual (% used, alert level)
  - Budget forecast (on track, trending over, trending under)
  - Budget alerts (active, by severity)
  - Budget history (previous periods)
- **Actions**:
  - Create/edit budget
  - Set alert threshold
  - View budget detail
  - Acknowledge alert
  - Adjust forecast
- **Backend Dependency**:
  - Policy Engine Service (budget enforcement)
  - Cost Intelligence Service (cost tracking)
- **Data Models**:
  - Budget (budget_id, service/resource_group, amount, period, alert_threshold_percent)
  - BudgetAlert (alert_id, budget_id, actual_amount, percent_used, alert_level, created_at)

#### Chargeback and Showback
- **Purpose**: Allocate cloud costs to teams/projects/departments
- **Shows**:
  - Cost allocation by business unit (team, project, cost center)
  - Chargeback statement (by period, by cost center)
  - Showback dashboard (internal cost visibility)
  - Chargeback history (trends, disputes)
- **Actions**:
  - View allocation detail
  - Edit allocation rules
  - Generate chargeback report
  - Export chargeback statement
- **Backend Dependency**:
  - Cost Intelligence Service (chargeback calculation)
  - Marketplace Billing Service (chargeback reporting)
- **Data Models**:
  - CostAllocation (allocation_id, cost_center, resource_tag, allocation_percent, cost_amount, period)
  - ChargebackStatement (statement_id, cost_center, period, total_cost, invoice_id)

#### Unit Economics and Forecasting
- **Purpose**: Cost per business unit (cost per revenue, cost per user, etc.)
- **Shows**:
  - Unit economics (cost per mission, per agent execution, per approval)
  - Cost per revenue metric
  - Cost per user/department
  - Forecast next month (by trend, by model)
  - Forecast next quarter
  - Scenario modeling (if we scale agents, if we add cloud regions, etc.)
- **Actions**:
  - View unit economics detail
  - Adjust forecast model
  - Run scenario model
  - Export forecast
- **Backend Dependency**:
  - Cost Intelligence Service (forecasting)
  - Business Outcome Service (revenue/mission mapping)
- **Data Models**:
  - UnitMetric (metric_id, metric_type, value_per_unit, period)
  - Forecast (forecast_id, model_type, period, projected_cost, confidence_interval)

---

## 7. COMPLIANCE & EVIDENCE VAULT

### Purpose
Centralized repository for execution receipts, audit trails, compliance reports, and evidence export. For compliance officers, auditors, and regulatory teams.

### Audience
- **Compliance officers**: framework mapping, reporting
- **Auditors**: receipt verification, chain-of-custody
- **CFO / Finance**: SOX and financial control evidence
- **Legal / Privacy**: GDPR, CCPA, privacy evidence
- **Security**: SOC 2, ISO 27001, CIS evidence

### Key Pages

#### Execution Receipts and Evidence Ledger
- **Purpose**: Browse and verify all execution receipts
- **Shows**:
  - Receipt list (filterable by date, actor, action, decision, receipt_id)
  - Receipt summary (count by decision type, by actor, by resource)
  - Receipt detail view (full decision trace, proof chain, crypto proof)
  - Receipt verification status (verified, failed, pending)
  - Receipt export (PDF, JSON, CSV)
- **Actions**:
  - Search receipts
  - Filter receipts
  - View receipt detail
  - Verify receipt
  - Export receipt
  - Print receipt
  - View proof chain
- **Backend Dependency**:
  - Receipt Service (receipt storage and retrieval)
  - Compliance Evidence Service (export)
- **Data Models**:
  - ExecutionReceipt (receipt_id, actor_id, resource, action, decision, timestamp, chain_hash, signature, policy_version)
  - ReceiptDetail (receipt_id, policy_rules_applied, attestations_checked, constraints_applied, obligations)

#### Compliance Reports and Framework Mapping
- **Purpose**: Evidence against compliance frameworks (SOC 2, ISO 27001, HIPAA, SOX, GDPR, EU AI Act, FFIEC, CMMC, NIST 800-171)
- **Shows**:
  - Framework coverage (% of controls mapped to evidence)
  - Compliance status (compliant, exception, non-compliant, pending evidence)
  - Evidence by framework (mapped receipts, audit trails, configuration snapshots)
  - Control effectiveness (% of actions governed, % of decisions traced)
  - Evidence timeline (when evidence was collected, when expires)
- **Actions**:
  - View framework coverage
  - View mapped evidence
  - Request evidence gap review
  - Export compliance report
  - Schedule evidence refresh
- **Backend Dependency**:
  - Compliance Evidence Service (framework mapping)
  - Receipt Service (backing evidence)
- **Data Models**:
  - FrameworkMapping (mapping_id, framework_id, control_id, evidence_id, receipt_ids, status, evidence_date)
  - ComplianceReport (report_id, framework_id, generated_at, control_status, evidence_count, gaps)

#### Audit Reports
- **Purpose**: Historical audit and governance traces for forensic analysis
- **Shows**:
  - Audit log (decision authority, decision change, policy change, approval, denial, escalation)
  - Audit trail by actor (all actions by identity)
  - Audit trail by resource (all decisions for resource)
  - Audit trail by policy (all evaluations of policy version)
  - Audit retention status (compliant with policy, exempt, archival status)
- **Actions**:
  - Search audit log
  - Export audit report
  - View entry detail
  - Request long-term archival
- **Backend Dependency**:
  - Receipt Service (audit source)
  - Compliance Evidence Service (archival)
- **Data Models**:
  - AuditEntry (entry_id, entry_type, actor_id, resource_id, action, timestamp, details, receipt_id)
  - AuditReport (report_id, start_date, end_date, entry_count, exported_at, export_format)

#### Evidence Export and Retention
- **Purpose**: Export evidence for external audit, regulatory reporting, and long-term archival
- **Shows**:
  - Evidence export jobs (status, format, size, export_date)
  - Export history (previous exports, download urls)
  - Retention policies (by evidence type, by framework)
  - Archival status (in hot storage, in archive storage, deleted)
- **Actions**:
  - Create export job
  - Download export
  - View export detail
  - Schedule retention
  - Request archival
  - Purge expired evidence
- **Backend Dependency**:
  - Compliance Evidence Service (export and archival)
  - Receipt Service (evidence source)
- **Data Models**:
  - EvidenceExport (export_id, format, start_date, end_date, status, generated_at, download_url, size_bytes)
  - RetentionPolicy (policy_id, evidence_type, retention_years, archival_storage, purge_after)

#### Proof Chain Verification
- **Purpose**: Validate receipt authenticity and chain-of-custody
- **Shows**:
  - Proof chain (receipt hash → parent hash → root hash)
  - Signature verification (valid/invalid)
  - Chain integrity (unbroken links, no tampering detected)
  - Timestamp validation
  - Signer identity verification
- **Actions**:
  - Verify single receipt
  - Verify receipt chain
  - View verification detail
  - Request chain audit
- **Backend Dependency**:
  - Receipt Service (verification)
- **Data Models**:
  - ProofChain (chain_id, receipts_in_chain, verified_at, verification_status, integrity_check)
  - VerificationDetail (verification_id, receipt_id, hash_valid, signature_valid, chain_valid, timestamp_valid, signer_valid)

---

## 8. SECURITY INTELLIGENCE

### Purpose
Aggregate security findings, credential risk, threat paths, and trust graph. For security operations, incident response, and threat hunting.

### Audience
- **CISO / Security leadership**: security posture overview
- **Security operations**: incident and anomaly response
- **Threat hunters**: attack path analysis
- **Cloud security engineers**: infrastructure risk

### Key Pages

#### Security Dashboard
- **Purpose**: At-a-glance security posture
- **Shows**:
  - Security findings (count by severity, by category)
  - Critical findings (high/critical only, by risk)
  - Secret/credential issues (exposed, overdue for rotation, weak)
  - Behavioral anomalies detected today
  - Privilege escalation paths (count, top targets)
  - Trust graph anomalies
  - SIEM integration status
- **Actions**:
  - Drill into finding
  - View remediation workflow
  - Acknowledge finding
  - Request exception
- **Backend Dependency**:
  - Security Intelligence Service (findings)
  - SIEM/EDR integration (alert ingestion)
- **Data Models**:
  - SecurityFinding (finding_id, title, description, severity, category, source, detected_at)
  - FindingStatus (finding_id, status, assigned_to, due_date, remediation_status)

#### Secret Scanning
- **Purpose**: Detect and manage leaked or exposed credentials
- **Shows**:
  - Scan results (by scan job, by date, by repository)
  - Exposed secrets (by type: API keys, passwords, tokens)
  - Exposed secret locations (source, exposure date, blast radius)
  - Rotation status (rotated, pending rotation, overdue)
  - False positive management
- **Actions**:
  - View secret detail
  - Trigger rotation
  - Mark false positive
  - View rotation history
  - Request emergency rotation
- **Backend Dependency**:
  - Security Intelligence Service (secret scanning)
  - NHI Lifecycle Service (credential rotation)
- **Data Models**:
  - SecretScan (scan_id, source_system, scan_date, secrets_found)
  - ExposedSecret (secret_id, scan_id, secret_type, location, exposed_date, rotation_status)

#### Machine Credentials and Rotation
- **Purpose**: Manage service account and workload identity credentials
- **Shows**:
  - Credentials by identity (by service account, managed identity, API key)
  - Credential age (created date, last rotated)
  - Rotation schedule (due dates, overdue)
  - Rotation history (by credential, by identity)
  - Credential risk (weak, exposed, long-lived, shared)
- **Actions**:
  - View credential detail
  - Trigger rotation
  - Schedule rotation
  - View rotation history
  - Mark as compromised
- **Backend Dependency**:
  - Security Intelligence Service (credential risk)
  - NHI Lifecycle Service (credential rotation)
- **Data Models**:
  - Credential (credential_id, identity_id, credential_type, created_at, last_rotated_at, next_rotation_due, status)
  - RotationSchedule (schedule_id, credential_id, frequency, last_rotated, next_due, status)

#### Trust Graph
- **Purpose**: Visualize trust relationships and identify dangerous paths
- **Shows**:
  - Trust network graph (nodes: identities, edges: trust relationships)
  - Dangerous paths (user → admin → privileged_system, etc.)
  - Trust decay visualization (trust score over time)
  - Trust anomalies (unusual trust grants, orphaned trusts)
  - Trust by signal (attestations, proof-of-effort, etc.)
- **Actions**:
  - Explore graph nodes
  - Filter by relationship type
  - View node detail
  - Drill into relationship
  - Export graph
  - Identify attack paths
- **Backend Dependency**:
  - Security Intelligence Service (trust graph)
  - Identity Intelligence Service (identity relationships)
- **Data Models**:
  - TrustNode (node_id, identity_id, trust_score, trust_zone, risk_level)
  - TrustEdge (edge_id, source_node_id, target_node_id, relationship_type, trust_weight, decay_factor)

#### Attack Path Analysis
- **Purpose**: Identify privilege escalation and lateral movement paths
- **Shows**:
  - Attack paths (from identity to sensitive resource, by hop count)
  - Path risk scoring (exploitability, impact)
  - Path components (controls bypassed, weak links)
  - Attack surface metrics (paths count, coverage)
  - Active threats on paths (misconfigurations, unpatched systems)
- **Actions**:
  - View path detail
  - See remediation for weak link
  - Simulate attack path
  - Prioritize remediation
- **Backend Dependency**:
  - Security Intelligence Service (attack path analysis)
  - Cloud Governance Service (resource state)
- **Data Models**:
  - AttackPath (path_id, source_identity, target_resource, hops, risk_score, path_length)
  - PathComponent (component_id, path_id, step_number, control_type, control_status, bypass_likelihood)

#### Identity Threat Wall
- **Purpose**: Block or constrain high-risk identities from sensitive actions
- **Shows**:
  - Identities in threat wall (identity_id, reason, added_by, added_date)
  - Threat wall rules (policy applied, constraints, allowed/denied actions)
  - Threat wall incidents (blocked attempts, escalations)
  - Threat wall effectiveness metrics
- **Actions**:
  - Add identity to threat wall
  - View threat wall rule
  - Modify constraints
  - Remove identity (with approval)
  - View blocked attempts
- **Backend Dependency**:
  - Policy Engine Service (threat wall enforcement)
  - Security Intelligence Service (threat identification)
  - Runtime Authority Service (block enforcement)
- **Data Models**:
  - ThreatWallEntry (entry_id, identity_id, reason, constraint_type, added_at, added_by)
  - ThreatWallIncident (incident_id, entry_id, attempted_action, denied_at, actor_notified)

---

## 9. OPERATIONS & REMEDIATION

### Purpose
Operational visibility, incident management, ITSM integration, and automated remediation tracking.

### Audience
- **Operations team**: daily incident management
- **SRE / Platform team**: service health and performance
- **Incident commander**: escalation and severity tracking

### Key Pages

#### Platform Health and Status
- **Purpose**: Real-time service health
- **Shows**:
  - Service status (all green/yellow/red)
  - Endpoint health (latency p50/p95/p99, error rate)
  - Dependency health (policy service, receipt service, cloud integrations)
  - Resource usage (CPU, memory, disk, network)
  - Active incidents (by severity, by service)
- **Actions**:
  - Drill into endpoint status
  - View service logs
  - Check dependency
  - View metrics
- **Backend Dependency**:
  - Operations service (metrics collection)
  - Runtime Authority Service (endpoint health)
- **Data Models**:
  - ServiceStatus (service_id, status, uptime_percent, last_incident, mttr)
  - EndpointHealth (endpoint_id, latency_p50, latency_p95, error_rate, last_check_at)

#### Incident and Alert Management
- **Purpose**: Track incidents and alerts
- **Shows**:
  - Active incidents (severity, service, created_at, age)
  - Alert history (by service, by date)
  - Incident SLA status (on track, breached)
  - Mean time to detection (MTTD)
  - Mean time to resolution (MTTR)
- **Actions**:
  - View incident detail
  - Create incident
  - Update severity
  - Assign owner
  - Acknowledge alert
  - Resolve incident
- **Backend Dependency**:
  - ITSM / Remediation Service (incident state)
  - Operations service (alert source)
- **Data Models**:
  - Incident (incident_id, service, severity, created_at, assigned_to, status, sla_breach)
  - Alert (alert_id, service, alert_type, triggered_at, severity, incident_id)

#### ITSM and Ticket Integration
- **purpose**: Sync with external ITSM systems (ServiceNow, Jira, etc.)
- **Shows**:
  - Ticket integrations (system, sync status, last sync)
  - Created tickets (by FrontDesk, count, status)
  - Synced tickets (from external ITSM, count, status)
  - Ticket history (by incident, by service)
  - Sync errors (count, type)
- **Actions**:
  - View ticket detail
  - Create ticket
  - Sync ticket
  - Resolve sync error
  - Manual force sync
- **Backend Dependency**:
  - ITSM / Remediation Service (ticket sync)
  - Recommendation Service (ticket workflow)
- **Data Models**:
  - TicketIntegration (integration_id, system_name, auth_status, last_sync_at)
  - Ticket (ticket_id, external_system, external_ticket_id, title, status, synced_at)

#### Remediation Workflows
- **Purpose**: Automated remediation actions and tracking
- **Shows**:
  - Remediation workflows (by finding/incident type)
  - Remediation jobs (in progress, completed, failed)
  - Remediation effectiveness (% issues resolved by automation)
- **Actions**:
  - Trigger remediation
  - View remediation status
  - Manual remediation approval
  - View remediation logs
- **Backend Dependency**:
  - ITSM / Remediation Service (remediation execution)
  - Recommendation Service (workflow state)
- **Data Models**:
  - RemediationWorkflow (workflow_id, trigger_type, steps, approval_required)
  - RemediationJob (job_id, workflow_id, triggered_by, started_at, completed_at, status)

#### Runtime Diagnostics and Debugging
- **Purpose**: Troubleshoot authorization and receipt issues
- **Shows**:
  - Authorization latency dashboard
  - Receipt verification failures (count, error types)
  - Decision distribution (% by decision type)
  - Constrained permit rate
  - Escalation turnaround
  - Fail-closed denials
- **Actions**:
  - Run test authorization
  - Test receipt verification
  - Clear cache
  - View decision trace
  - Debug receipt chain
- **Backend Dependency**:
  - Runtime Authority Service (diagnostics)
  - Receipt Service (verification)
- **Data Models**:
  - RuntimeMetric (metric_id, metric_type, timestamp, value, unit)
  - DiagnosticTrace (trace_id, request_id, steps, timings, decision_rationale)

---

## 10. CONNECTOR MARKETPLACE

### Purpose
Browseable and configurable SaaS and cloud integrations. For operators and security teams enabling business connectors.

### Audience
- **Platform operators**: connector selection and configuration
- **Security architects**: connector security review
- **Business operations**: connector functionality validation

### Key Pages

#### Connector Marketplace
- **Purpose**: Browse and enable SaaS and cloud connectors
- **Shows**:
  - Available connectors (by category: CRM, HCM, ITSM, cloud, etc.)
  - Connector details (name, icon, description, supported_actions, auth_type, status)
  - Installed connectors (status, config, last_sync)
  - Connector reviews (rating, adoption count, issues)
- **Actions**:
  - Browse connector catalog
  - View connector detail
  - Install connector
  - Configure connector
  - Test connector connectivity
  - View connector logs
- **Backend Dependency**:
  - Marketplace Connector Gateway (connector registry)
  - Connector Gateway (authentication and configuration)
- **Data Models**:
  - Connector (connector_id, name, provider, auth_type, supported_actions, documentation_url)
  - InstalledConnector (installation_id, tenant_id, connector_id, config, auth_status, last_sync_at)

#### Agent Packs
- **Purpose**: Pre-built agent templates and configurations
- **Shows**:
  - Available agent packs (by category, by provider)
  - Agent pack details (name, description, included_agents, required_integrations)
  - Installed agent packs (status, agents_deployed)
- **Actions**:
  - Browse agent packs
  - View pack detail
  - Install pack
  - View agents from pack
  - Customize agent from pack
- **Backend Dependency**:
  - Marketplace Billing Service (pack entitlements)
  - Agent Governance Service (agent instantiation)
- **Data Models**:
  - AgentPack (pack_id, name, provider, agents_included, supported_integrations, version)
  - InstalledAgentPack (installation_id, tenant_id, pack_id, deployed_agents_count)

---

## 11. ADMIN, BILLING & DEPLOYMENT

### Purpose
Commercial, subscription, and deployment management. For administrators, finance, and operators.

### Audience
- **Tenant administrator**: subscription and deployment
- **Finance**: billing and usage
- **Cloud operators**: deployment and upgrades

### Key Pages

#### Onboarding Wizard
- **Purpose**: First-run experience for new tenants
- **Shows**:
  - Step-by-step wizard (company info → connectors → agents → policies → go-live)
  - Wizard progress
  - Completion checklist
- **Actions**:
  - Complete step
  - Skip step
  - Go back
  - Review all steps
  - Finish onboarding
- **Backend Dependency**:
  - Marketplace Billing Service (tenant creation)
  - Connector Gateway (connector setup)
  - Agent Governance Service (agent setup)
- **Data Models**:
  - OnboardingProgress (tenant_id, step_id, completed_at, data_provided)

#### Customer Portal
- **Purpose**: Tenant management and account administration
- **Shows**:
  - Tenant info (name, plan, users, features enabled)
  - Users and roles (admin, operator, reviewer, viewer)
  - Connected systems (list of integrations)
  - Deployment mode (SaaS, customer Azure, on-prem, managed service)
  - Support contact and ticket history
- **Actions**:
  - Edit tenant info
  - Add user
  - Edit user role
  - Configure connector
  - Change deployment mode
  - View support tickets
  - Open support ticket
- **Backend Dependency**:
  - Marketplace Billing Service (tenant administration)
  - Identity Intelligence Service (user provisioning)
- **Data Models**:
  - Tenant (tenant_id, name, plan_id, created_at, admin_contact)
  - TenantUser (user_id, tenant_id, email, roles, created_at)

#### Billing and Subscription
- **Purpose**: Subscription, usage, and billing management
- **Shows**:
  - Subscription info (plan, tier, renewal_date, payment_method)
  - Usage metrics (agents deployed, decisions_per_month, connectors_enabled)
  - Billing summary (current month, last month, trend)
  - Invoice history (by date, status, downloadable)
  - Payment methods (credit cards, billing contact)
  - Cost forecast (based on current usage)
- **Actions**:
  - View invoice
  - Download invoice
  - Update payment method
  - Change plan
  - Request quote
  - View usage trends
- **Backend Dependency**:
  - Marketplace Billing Service (billing data)
  - Operations service (usage tracking)
- **Data Models**:
  - Subscription (subscription_id, tenant_id, plan_id, created_at, renews_at, status)
  - Invoice (invoice_id, subscription_id, amount, date, status, download_url)
  - UsageMetric (month, metric_type, value, price_per_unit)

#### Deployment and Configuration
- **Purpose**: Choose and configure deployment model
- **Shows**:
  - Deployment mode options (Hosted SaaS, Customer Azure, On-prem, Managed Service)
  - Current deployment (mode, region, version, update_available)
  - Update history (versions deployed, date)
  - Configuration (SSL cert, custom domain, API keys)
  - Upgrade path (available versions, breaking changes)
- **Actions**:
  - Change deployment mode
  - Configure custom domain
  - Upload SSL cert
  - Apply upgrade
  - Rollback version
- **Backend Dependency**:
  - Deployment Manager (deployment orchestration)
  - Marketplace Billing Service (deployment entitlement)
- **Data Models**:
  - Deployment (deployment_id, tenant_id, mode, region, version, created_at, upgraded_at)
  - DeploymentConfig (config_id, deployment_id, custom_domain, ssl_cert_status, api_key_count)

#### Help and Support
- **Purpose**: Documentation, support tickets, and billing support
- **Shows**:
  - Help documentation (by topic, searchable)
  - FAQ
  - Support ticket history (by status, by date)
  - Support contact info
  - Status page (platform availability)
- **Actions**:
  - Search help docs
  - Create support ticket
  - View ticket status
  - Chat with support
  - View status page
- **Backend Dependency**:
  - ITSM / Remediation Service (ticket management)
  - Marketplace Billing Service (support routing)
- **Data Models**:
  - SupportTicket (ticket_id, tenant_id, subject, status, priority, created_at, assigned_to)
  - HelpArticle (article_id, title, body, topic, created_at, updated_at, views)

#### Legal and Privacy
- **Purpose**: Terms, privacy, and compliance links
- **Shows**:
  - Terms of Service
  - Privacy Policy
  - Data Processing Agreement (DPA)
  - Acceptable Use Policy
  - Link to compliance certifications (SOC 2, ISO 27001, etc.)
- **Actions**:
  - View document
  - Download document
  - Request custom DPA
  - Acknowledge ToS (on signup)
- **Backend Dependency**:
  - Marketplace Billing Service (legal document storage)
- **Data Models**:
  - LegalDocument (doc_id, doc_type, version, created_at, content, download_url)

---

## Platform Sitemap Summary

```
FrontDesk
├── Workspace (What's happening now?)
│   ├── Overview / Command Center
│   ├── Revenue Impact Dashboard
│   ├── Step-Up / Approval Queue
│   ├── Active Agents and Workflows
│   └── Business Outcomes and Recent History
│
├── Control (How do I configure policies?)
│   ├── Policy Engine
│   ├── Authority Configuration
│   ├── Boundary Configuration
│   ├── Tenant and Connector Settings
│   ├── Execution History and Governance Trace
│   └── Runtime Diagnostics
│
├── Agents & Automation (What agents/workflows exist?)
│   ├── Agent Factory
│   ├── Agent Governance Dashboard
│   ├── Agent Privilege Manager
│   ├── Workflow Execution and History
│   └── Copilot and Microsoft Foundry Integration
│
├── Identity Governance (Who/what has access?)
│   ├── Identity Overview
│   ├── Identity Details and Timeline
│   ├── Human Identity Lifecycle
│   ├── Machine Identity Lifecycle
│   ├── Identity Risk Scoring and Anomalies
│   ├── JIT (Just-In-Time) Access Analysis
│   └── Access Certification
│
├── Cloud & CI/CD (What infrastructure changes?)
│   ├── Azure Resource Discovery and Details
│   ├── Multi-Cloud Identity Discovery
│   ├── Landing Zone and Network Topology
│   ├── CI/CD Pipeline Governance
│   ├── Policy Engine for Infrastructure
│   └── Cloud Optimization Recommendations
│
├── Cost & Revenue (What's the business impact?)
│   ├── Cloud Cost Analysis
│   ├── Machine Identity Cost Attribution
│   ├── Revenue Impact Tracking
│   ├── Budget Governance and Alerts
│   ├── Chargeback and Showback
│   └── Unit Economics and Forecasting
│
├── Compliance & Evidence (Where's the proof?)
│   ├── Execution Receipts and Evidence Ledger
│   ├── Compliance Reports and Framework Mapping
│   ├── Audit Reports
│   ├── Evidence Export and Retention
│   └── Proof Chain Verification
│
├── Security Intelligence (What are the threats?)
│   ├── Security Dashboard
│   ├── Secret Scanning
│   ├── Machine Credentials and Rotation
│   ├── Trust Graph
│   ├── Attack Path Analysis
│   └── Identity Threat Wall
│
├── Operations & Remediation (What needs attention?)
│   ├── Platform Health and Status
│   ├── Incident and Alert Management
│   ├── ITSM and Ticket Integration
│   ├── Remediation Workflows
│   └── Runtime Diagnostics and Debugging
│
├── Connector Marketplace (What systems connect?)
│   ├── Connector Marketplace
│   └── Agent Packs
│
└── Admin, Billing & Deployment (How do I manage the platform?)
    ├── Onboarding Wizard
    ├── Customer Portal
    ├── Billing and Subscription
    ├── Deployment and Configuration
    ├── Help and Support
    └── Legal and Privacy
```

---

## Implementation Status and Gaps

### By Platform Area

| Area | Current Pages | Status | Key Gaps |
|---|---|---|---|
| Workspace | 5-6 | UI scaffolded (C) | Backend service wiring |
| Control | 6 | UI scaffolded (C) | Policy engine implementation, infrastructure policy |
| Agents & Automation | 5 | UI scaffolded (C) | Agent factory backend, framework integrations |
| Identity Governance | 7 | UI scaffolded (D) | Service discovery, risk scoring engine |
| Cloud & CI/CD | 6 | UI scaffolded (D) | Cloud APIs, CI/CD service integration |
| Cost & Revenue | 6 | UI only (D) | Azure cost API, attribution logic |
| Compliance & Evidence | 5 | Mostly A/D | Framework mappers, export service |
| Security Intelligence | 6 | UI only (D) | Anomaly detection, threat analysis engine |
| Operations | 5 | UI scaffolded (C) | Metrics, ITSM integrations |
| Connectors | 2 | UI only (D) | SaaS connector implementations |
| Admin & Deployment | 6 | Mostly D | Subscription/billing service, deployment automation |

---

## Next Steps

1. **Wire UI to backend services** (Workspace, Control, Operations)
2. **Implement missing backend services** (Policy Engine, CI/CD Governance, Cost Intelligence, etc.)
3. **Add connector implementations** (Zoho, TalentGenius, Salesforce, ServiceNow, etc.)
4. **Build discovery and scanning services** (Identity discovery, secret scanning, anomaly detection)
5. **Create compliance framework mappers**
6. **Implement ITSM and ticket integrations**
7. **Build subscription and billing service**
8. **Test and harden multi-cloud deployments**

---

End of Platform Sitemap
