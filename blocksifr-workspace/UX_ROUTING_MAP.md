# FrontDesk UX Routing Map

## Purpose

Maps all current UI pages and components to intended FrontDesk platform areas. Identifies consolidation opportunities, missing pages, and deprecated surfaces.

---

## Current UX Inventory (from frontdesk-ui and verifiedtrust-nova)

### WORKSPACE AREA

| Current Route/Page | Current Label | Intended Label | Platform Area | Status | Reason | Backend Dependency | Action |
|---|---|---|---|---|---|---|---|
| / | Home/Overview | FrontDesk Command Center | Workspace | **KEEP** | Core dashboard, high value | Overview service | Wire to backend |
| /overview | Overview | FrontDesk Command Center | Workspace | **MERGE** | Duplicate of / | Overview service | Delete, use root |
| /revenue-dashboard | Revenue Impact Dashboard | Revenue Impact Dashboard | Workspace | **KEEP** | Core business metric | Business Outcome Svc | Wire to backend |
| /stepup-queue | Step-Up Approvals | Pending Approvals Queue | Workspace | **KEEP** | Core approval workflow | Recommendation Svc | Wire to backend |
| /agent-factory | Agent Factory | Agent Factory Wizard | Agents & Automation | **KEEP** | Core agent creation | Agent Governance Svc | Wire to backend |
| /decisions | Decisions | Recent Authorization Decisions | Workspace | **KEEP** | Activity visibility | Runtime Authority Svc | Wire to backend |
| /receipts | Receipts | Execution Receipts Ledger | Compliance & Evidence | **KEEP** | Core evidence | Receipt Service | Wire to backend |
| /receipt/:id | Receipt Detail | Receipt Detail View | Compliance & Evidence | **KEEP** | Drill-into detail | Receipt Service | Wire to backend |
| /grants | Authority Grants | Grants and Authority | Control | **MOVE** | Policy/authority config | Policy Engine Svc | Create in Control area |
| /attestations | Attestations | Identity Attestations | Identity Governance | **MOVE** | Identity state | NHI Lifecycle Svc | Create in Identity area |
| /integrations | Integrations | Connector Integrations | Connector Marketplace | **MOVE** | Should be in marketplace | Connector Gateway | Move to Marketplace |
| /compliance | Business Change History | Compliance & Evidence | Compliance & Evidence | **KEEP** | Rename clearer | Compliance Evidence Svc | Update label |
| /settings | Settings | Platform Settings | Control | **MOVE** | Admin/config area | Various | Move to Control |
| /agent-packs | Agent Packs | Agent Packs | Connector Marketplace | **MOVE** | Should be in marketplace | Marketplace Connector | Move to Marketplace |
| /mhi-lifecycle | Machine Identity Lifecycle | Machine Identity Lifecycle | Identity Governance | **KEEP** | Rename to "Non-Human Identity..." | NHI Lifecycle Svc | Relabel |
| /identity-risk-scoring | Identity Risk Scoring | Identity Risk and Anomalies | Security Intelligence | **MOVE** | Security domain | Security Intelligence Svc | Move to Security area |
| /jit-access | Just-In-Time Access | JIT Access Analysis | Identity Governance | **KEEP** | Identity control | Identity Intelligence Svc | Create in Identity area |
| /access-certification | Access Certification | Access Certification | Identity Governance | **KEEP** | Identity compliance | Identity Intelligence Svc | Create in Identity area |
| /runtime-governance | Runtime Governance | Runtime Authority (Control Panel) | Control | **KEEP** | Admin debugging | Runtime Authority Svc | Rename |
| /rap-decision-engine | RAP Decision Engine | Runtime Authority Diagnostics | Control | **MERGE** | Duplicate of runtime-governance | Runtime Authority Svc | Consolidate into runtime-governance |
| /policy-engine | Policy Engine | Policy Engine Configuration | Control | **KEEP** | Core config surface | Policy Engine Svc | Create when service built |
| /machine-credentials | Machine Credentials | Credential Management & Risk | Security Intelligence | **MOVE** | Security domain | Security Intelligence Svc | Move to Security area |
| /secret-scanner | Secret Scanner | Secret and Credential Scanning | Security Intelligence | **MOVE** | Security domain | Security Intelligence Svc | Move to Security area |
| /trust-graph | Trust Graph | Trust Graph Visualization | Security Intelligence | **MOVE** | Security domain | Security Intelligence Svc | Move to Security area |
| /attack-paths | Attack Paths | Attack Path Analysis | Security Intelligence | **MOVE** | Security domain | Security Intelligence Svc | Move to Security area |
| /admin-diagnostics | Admin Diagnostics | Admin Diagnostics | Control | **KEEP** | Troubleshooting surface | Runtime Authority Svc | Relabel to "Runtime Diagnostics" |
| /nhi-lifecycle | Non-Human Identity Lifecycle | Machine Identity Lifecycle | Identity Governance | **KEEP** | Core identity management | NHI Lifecycle Svc | Ensure backend exists |
| /customer-portal | Customer Portal | Customer Portal | Admin & Billing | **KEEP** | Account management | Marketplace Billing Svc | Create when service built |
| /connector-marketplace | Connector Marketplace | Connector Marketplace | Connector Marketplace | **KEEP** | Integration hub | Marketplace Connector | Create when service built |
| /mission-builder | Mission Builder | Agent Mission Setup | Agents & Automation | **KEEP** | Business outcome definition | Business Outcome Svc | Create when service built |
| /onboarding | Onboarding | Onboarding Wizard | Admin & Billing | **KEEP** | First-run experience | Marketplace Billing Svc | Create when service built |
| /demos | Demos | Demo Scenarios | Workspace | **DEPRECATE** | For pilot/demo only, remove before GA | Mock data | Delete after pilot |
| /labs | Labs | Experimental Features | (Special) | **DEPRECATE** | Experimental only, remove before GA | Various | Delete before GA |

### verifiedtrust-nova EXTENDED CAPABILITIES (New Platform Area Pages)

| Current Page | Intended Label | Platform Area | Implementation Status | Action |
|---|---|---|---|---|
| AgentPrivilegeManager | Agent Privilege Manager | Agents & Automation | D | Create page when service ready |
| CopilotInterception | Copilot Interception Rules | Agents & Automation | D | Create page when service ready |
| OpenClaw | OpenClaw Integration | Agents & Automation | D | Create page when service ready |
| SecurityAI | Security AI Findings | Security Intelligence | D | Create page when service ready |
| MachineIdentityOverview | Machine Identity Overview | Identity Governance | D | Create page when service ready |
| MachineIdentityDifferentiators | Machine Identity Differentiators | (Dashboard) | D | Merge into Machine Identity Overview |
| MachineIntelligence | Machine Intelligence | Security Intelligence | D | Create page when service ready |
| MachinePolicies | Machine Identity Policies | Identity Governance | D | Create page when service ready |
| MultiCloud | Multi-Cloud Governance | Cloud & CI/CD | D | Create page when service ready |
| CloudProvisioning | Cloud Provisioning | Cloud & CI/CD | D | Create page when service ready |
| CloudResources | Azure Resource Explorer | Cloud & CI/CD | D | Create page when service ready |
| CloudOptimization | Cloud Cost Optimization | Cost & Revenue | D | Create page when service ready |
| MachineCostAttribution | Machine Identity Cost Attribution | Cost & Revenue | D | Create page when service ready |
| Pipeline | CI/CD Pipeline Governance | Cloud & CI/CD | D | Create page when service ready |
| LandingZones | Landing Zone Governance | Cloud & CI/CD | D | Create page when service ready |
| AWSWellArchitected | AWS Well-Architected Review | Cloud & CI/CD | D | Create page when service ready |
| Analysis | Business Analysis Dashboard | Cost & Revenue | D | Create page when service ready |
| PlatformAssessment | Platform Assessment | (Special) | D | Merge into Overview or deprecate |
| CompetitiveComparison | Competitive Comparison | (Marketing) | G | Deprecate, move to marketing site |
| ITSMIntegrations | ITSM Integrations | Operations | D | Create page when service ready |
| TicketIntegrations | Ticket Integrations | Operations | D | Merge with ITSM Integrations |
| Automation | Automation Policies | Agents & Automation | D | Create page when service ready |
| AnomalyDashboard | Security Anomalies | Security Intelligence | D | Create page when service ready |
| Billing | Billing Dashboard | Admin & Billing | D | Create page when service ready |
| Subscription | Subscription Management | Admin & Billing | D | Merge with Billing |
| Pricing | Pricing Page | Admin & Billing | D | Create page when service ready |
| Support | Support & Help | Admin & Billing | D | Create page when service ready |
| StatusPage | Platform Status | Operations | D | Create page when service ready |
| TermsOfService | Terms of Service | Admin & Billing | G | Link from footer, hide from nav |
| PrivacyPolicy | Privacy Policy | Admin & Billing | G | Link from footer, hide from nav |
| HelpDocs | Help Documentation | Admin & Billing | D | Create page when service ready |
| ExecutiveDemo | Executive Demo | (Special) | D | Demo/pilot only, deprecate |
| MVPDemo | MVP Demo | (Special) | D | Demo/pilot only, deprecate |
| VerifiedTrustOverview | Verified Trust Overview | (Dashboard) | D | Merge into main Overview |
| RoadmapV2 | Product Roadmap | (Marketing) | G | Remove from product, move to website |
| Capabilities | Capabilities | (Marketing) | D | Move to help/docs or marketplace |

---

## Platform Area Navigation Structure

### WORKSPACE
```
Workspace/
├── 🏠 FrontDesk Command Center (Overview)
│   ├── [Governed Agents Running]
│   ├── [Decisions Today]
│   ├── [Pending Approvals]
│   └── [Recent Receipts]
├── 💰 Revenue Impact Dashboard
│   ├── [Revenue Generated]
│   ├── [Revenue Protected]
│   └── [Agent ROI]
├── ✓ Pending Approvals Queue
│   ├── [Step-Up Actions]
│   ├── [Escalations]
│   └── [Approval History]
└── 📊 Business Activity Log
    └── [Recent Outcomes]
```

### CONTROL (Admin & Configuration)
```
Control/
├── 🔐 Policy Engine
│   ├── [Active Policies]
│   ├── [Trust Thresholds]
│   ├── [Rate Limits]
│   └── [Policy Simulation]
├── 👤 Authority Configuration
│   ├── [Authority Grants]
│   ├── [Attestation Requirements]
│   └── [Approval Workflows]
├── 🛡️ Boundary Configuration
│   ├── [Protected Actions]
│   ├── [Sensitive Resources]
│   └── [Risk Zones]
├── 🔗 Tenant & Connectors
│   ├── [Tenant Settings]
│   ├── [Connected Systems]
│   └── [Data Retention]
├── 📋 Execution History & Trace
│   ├── [Decision Ledger]
│   ├── [Decision Trace]
│   └── [Policy Changes]
└── 🔧 Runtime Diagnostics
    ├── [Authorization Latency]
    ├── [Service Health]
    └── [Dependency Status]
```

### AGENTS & AUTOMATION
```
Agents & Automation/
├── 🏭 Agent Factory
│   ├── [Agent Templates]
│   ├── [Wizard Steps]
│   └── [Created Agents]
├── 📊 Agent Governance
│   ├── [Deployed Agents]
│   ├── [Execution Metrics]
│   └── [Error Analysis]
├── 🔐 Agent Privilege Manager
│   ├── [Permissions Matrix]
│   ├── [Scope Constraints]
│   └── [Guardrails]
├── ⚙️ Workflow Execution
│   ├── [Running Workflows]
│   ├── [Workflow History]
│   └── [Per-Stage Decisions]
└── 🤖 Copilot & Foundry
    ├── [Copilot Integration]
    └── [Foundry Deployments]
```

### IDENTITY GOVERNANCE
```
Identity Governance/
├── 👥 Identity Overview
│   ├── [Human Identity Stats]
│   ├── [Machine Identity Stats]
│   └── [Risk Distribution]
├── 📝 Identity Details
│   ├── [Human Identity Timeline]
│   ├── [Machine Identity Timeline]
│   └── [Risk Signals]
├── 🆕 Human Identity Lifecycle
│   ├── [New Hires]
│   ├── [Departures]
│   └── [Access Changes]
├── 🔧 Machine Identity Lifecycle
│   ├── [Service Accounts]
│   ├── [Managed Identities]
│   └── [Orphaned Identities]
├── ⚠️ Identity Risk & Anomalies
│   ├── [Risk Scores]
│   ├── [Anomalies]
│   └── [Escalations]
├── ⏱️ Just-In-Time Access
│   ├── [JIT Requests]
│   ├── [Active Sessions]
│   └── [Usage Audit]
└── ✓ Access Certification
    ├── [Active Certifications]
    ├── [Certification Items]
    └── [Removal Tracking]
```

### CLOUD & CI/CD
```
Cloud & CI/CD/
├── ☁️ Azure Resources
│   ├── [Resource Inventory]
│   ├── [Resource Details]
│   └── [Dependencies]
├── 🌍 Multi-Cloud
│   ├── [AWS Resources]
│   ├── [GCP Resources]
│   └── [Cross-Cloud Mapping]
├── 🏗️ Landing Zones
│   ├── [LZ Configuration]
│   ├── [Policy Validation]
│   └── [Network Topology]
├── 🔄 CI/CD Pipelines
│   ├── [Pipeline List]
│   ├── [Deployment Queue]
│   └── [Deployment History]
├── 📋 Policy Engine (Infrastructure)
│   ├── [IaC Policies]
│   ├── [Policy Simulation]
│   └── [Violations]
└── 💡 Cloud Optimization
    ├── [Rightsizing]
    ├── [Idle Resources]
    └── [Commitment Coverage]
```

### COST & REVENUE
```
Cost & Revenue/
├── 💵 Azure Cost Analysis
│   ├── [Cost by Service]
│   ├── [Cost by Tag]
│   └── [Cost Anomalies]
├── 🤖 Machine Identity Costs
│   ├── [Cost by Identity]
│   ├── [Usage vs. Cost]
│   └── [Cleanup Candidates]
├── 📈 Revenue Impact
│   ├── [Revenue Generated]
│   ├── [Revenue Protected]
│   └── [ROI Metrics]
├── 💰 Budget Governance
│   ├── [Budget vs. Actual]
│   ├── [Forecasts]
│   └── [Alerts]
├── 📊 Chargeback
│   ├── [Cost Allocation]
│   └── [Chargeback Reports]
└── 📉 Unit Economics
    ├── [Cost per Unit]
    ├── [Forecasting]
    └── [Scenario Modeling]
```

### COMPLIANCE & EVIDENCE
```
Compliance & Evidence/
├── 📜 Execution Receipts
│   ├── [Receipt Ledger]
│   ├── [Receipt Detail]
│   └── [Proof Chain]
├── ✓ Compliance Reports
│   ├── [Framework Mapping]
│   ├── [Control Status]
│   └── [Compliance Dashboard]
├── 📋 Audit Reports
│   ├── [Audit Log]
│   ├── [Audit Trail by Actor]
│   └── [Policy Changes]
├── 📤 Evidence Export
│   ├── [Export Jobs]
│   ├── [Export History]
│   └── [Retention Policies]
└── 🔗 Proof Chain Verification
    └── [Verification Results]
```

### SECURITY INTELLIGENCE
```
Security Intelligence/
├── 🛡️ Security Dashboard
│   ├── [Findings by Severity]
│   ├── [Critical Items]
│   └── [Incident Summary]
├── 🔑 Secret Scanning
│   ├── [Scan Results]
│   ├── [Exposed Secrets]
│   └── [Rotation Status]
├── 🤖 Machine Credentials
│   ├── [Credential Inventory]
│   ├── [Rotation Schedule]
│   └── [Risk Scoring]
├── 🕸️ Trust Graph
│   ├── [Graph Visualization]
│   ├── [Graph Analysis]
│   └── [Trust Signals]
├── 🗺️ Attack Paths
│   ├── [Attack Surface]
│   ├── [Path Simulation]
│   └── [Remediation Priority]
└── 🚨 Identity Threat Wall
    ├── [Flagged Identities]
    ├── [Threat Rules]
    └── [Incidents]
```

### OPERATIONS
```
Operations/
├── ⚙️ Platform Health
│   ├── [Service Status]
│   ├── [Endpoint Health]
│   └── [Resource Usage]
├── 🚨 Incidents & Alerts
│   ├── [Active Incidents]
│   ├── [Alert History]
│   └── [SLA Status]
├── 🎫 ITSM Integration
│   ├── [Ticket Sync Status]
│   ├── [Created Tickets]
│   └── [Sync Logs]
├── 🔧 Remediation
│   ├── [Remediation Jobs]
│   ├── [Remediation History]
│   └── [Effectiveness]
└── 🔍 Runtime Debugging
    ├── [Authorization Latency]
    ├── [Receipt Verification]
    └── [Decision Distribution]
```

### CONNECTOR MARKETPLACE
```
Connector Marketplace/
├── 📦 Connectors
│   ├── [Available Connectors]
│   ├── [Installed Connectors]
│   └── [Connector Details]
└── 📚 Agent Packs
    ├── [Available Packs]
    ├── [Installed Packs]
    └── [Pack Details]
```

### ADMIN, BILLING & DEPLOYMENT
```
Admin & Deployment/
├── 🚀 Onboarding
│   └── [Onboarding Wizard]
├── 👤 Customer Portal
│   ├── [Tenant Info]
│   ├── [Users & Roles]
│   └── [Connected Systems]
├── 💳 Billing
│   ├── [Subscription Info]
│   ├── [Usage Metrics]
│   ├── [Invoices]
│   └── [Payment Methods]
├── 🌍 Deployment
│   ├── [Deployment Mode]
│   ├── [Configuration]
│   └── [Version History]
├── ❓ Help & Support
│   ├── [Help Docs]
│   ├── [Support Tickets]
│   └── [Status Page]
└── ⚖️ Legal
    ├── [Terms of Service]
    ├── [Privacy Policy]
    └── [DPA]
```

---

## Page Consolidation Opportunities

### High Priority (Pre-Pilot)
1. **Delete /demos** - Demo/pilot only, use prod data before GA
2. **Delete /labs** - Experimental features, remove before shipping
3. **Merge /overview with /** - Duplicate homepage
4. **Merge /rap-decision-engine with /runtime-governance** - Same diagnostics purpose
5. **Move /settings to Control area** - Part of admin surface

### Medium Priority (Pre-GA)
1. **Move /machine-credentials to Security Intelligence** - Belongs in security domain
2. **Move /secret-scanner to Security Intelligence** - Belongs in security domain
3. **Move /trust-graph to Security Intelligence** - Belongs in security domain
4. **Move /attack-paths to Security Intelligence** - Belongs in security domain
5. **Move /integrations to Connector Marketplace** - System integrations section
6. **Move /agent-packs to Connector Marketplace** - Agent templates marketplace
7. **Move /identity-risk-scoring to Security Intelligence** - Risk is security domain
8. **Merge /subscription with /billing** - Same domain, single dashboard
9. **Create missing pages** for new platform areas when backends are ready

### Low Priority (Post-GA)
1. **Deprecate /competitive-comparison** - Move to marketing site
2. **Deprecate /roadmap** - Move to public roadmap site
3. **Hide legal pages from nav** - Link from footer only

---

## Missing UI Pages (To Create)

| Page | Platform Area | Purpose | Backend Service | Priority |
|---|---|---|---|---|
| Human Identity Lifecycle | Identity Governance | Provision, modify, deprovision humans | Identity Intelligence | P1 |
| Multi-Cloud Governance | Cloud & CI/CD | AWS, GCP, Azure unified view | Cloud Governance | P1 |
| Business Analysis Dashboard | Cost & Revenue | Revenue impact analysis | Business Outcome | P1 |
| Cloud Optimization Recommendations | Cost & Revenue | Rightsize, idle, commitment suggestions | Cost Intelligence | P2 |
| ITSM Ticket Integrations | Operations | ServiceNow, Jira sync | ITSM / Remediation | P2 |
| Copilot Interception | Agents & Automation | Copilot plugin governance | Agent Governance | P2 |
| Managed Identity Overview | Identity Governance | Azure managed identities | NHI Lifecycle | P2 |
| CI/CD Pipeline Governance | Cloud & CI/CD | GitHub Actions, Azure DevOps gate | CI/CD Governance | P1 |
| Landing Zone Validation | Cloud & CI/CD | Bicep/Terraform policy check | Cloud Governance | P2 |
| Compliance Frameworks | Compliance & Evidence | SOC 2, ISO 27001, etc. mapping | Compliance Evidence | P2 |
| Platform Status Page | Operations | Real-time service health | Operations | P2 |
| Cloud Cost Optimization | Cost & Revenue | Recommendations and savings | Cost Intelligence | P2 |

---

## Navigation and Information Architecture

### Top-Level Navigation

```
FrontDesk Platform Navigation

┌─────────────────────────────────────────────────────────────┐
│ 🏠 FrontDesk    [Workspace] [Control] [Agents] [Identity]   │
│                 [Cloud] [Cost] [Compliance] [Security]       │
│                 [Operations] [Marketplace] [Admin]           │
│                                        [🔔 Alerts] [👤 User] │
└─────────────────────────────────────────────────────────────┘
```

### Workspace-Level Secondary Navigation

```
When user clicks [Workspace]:
├─ FrontDesk Command Center
├─ Revenue Impact Dashboard
├─ Pending Approvals
└─ Business Activity Log
```

---

## URL Routing Changes

### Before (Current)
```
/overview
/revenue-dashboard
/stepup-queue
/agent-factory
/decisions
/receipts
/receipt/:id
/grants
/attestations
/integrations
/compliance
/settings
/agent-packs
/mhi-lifecycle
/identity-risk-scoring
/jit-access
/access-certification
/runtime-governance
/rap-decision-engine
/policy-engine
/machine-credentials
/secret-scanner
/trust-graph
/attack-paths
/admin-diagnostics
```

### After (Proposed)
```
/workspace/overview                    (new canonical path)
/workspace/revenue
/workspace/approvals
/agents/factory
/compliance/receipts
/compliance/receipt/:id
/control/policies
/control/authority
/control/boundary
/control/settings
/control/history
/control/runtime-diagnostics
/identity/humans
/identity/machines
/identity/risk
/identity/jit
/identity/certification
/cloud/resources
/cloud/multicloud
/cloud/landing-zones
/cloud/pipelines
/cost/analysis
/cost/revenue
/cost/budget
/cost/optimization
/security/dashboard
/security/credentials
/security/trust-graph
/security/attack-paths
/security/threat-wall
/operations/health
/operations/incidents
/operations/itsm
/operations/remediation
/marketplace/connectors
/marketplace/agent-packs
/admin/onboarding
/admin/portal
/admin/billing
/admin/deployment
/admin/help
```

---

## Role-Based Navigation

### User Role (Business Operator)
- Primary: Workspace (overview, revenue, approvals)
- Secondary: Connector Marketplace (browse integrations)
- Tertiary: Agent & Automation (monitor agent execution)

### Reviewer Role (Approval Authority)
- Primary: Workspace (pending approvals)
- Secondary: Control (approval workflows)
- Tertiary: Identity Governance (understand context)

### Admin Role (Platform Administrator)
- Primary: Control (policy, authority, configuration)
- Secondary: Operations (health, incidents)
- Tertiary: Admin & Billing (deployment, support)

### Security Role (Security Architect)
- Primary: Security Intelligence (findings, threats)
- Secondary: Identity Governance (risk scores)
- Tertiary: Cloud & CI/CD (resource governance)

### Compliance Role (Compliance Officer)
- Primary: Compliance & Evidence (receipts, reports)
- Secondary: Control (audit trail, governance trace)
- Tertiary: Admin & Billing (legal, policy)

### Executive Role (CRO / CFO)
- Primary: Workspace (revenue, business impact)
- Secondary: Cost & Revenue (cost, ROI, forecast)
- Tertiary: Overview (platform health)

---

## Key Messaging Changes (Customer Language)

| Current Language | Proposed Language | Platform Area | Reason |
|---|---|---|---|
| "TTP Protocol" | "Trust Transfer Protocol" | (Technical) | Spell out acronym for customers |
| "RAP Decision Engine" | "Runtime Authority" | Runtime Core | Customer-facing abstraction |
| "SCIM-RE" | "Execution Governance" | (Technical) | Don't expose protocol names |
| "Receipts" | "Execution Receipts" | Compliance | Clarify purpose |
| "Trust Graph" | "Trust Network" | Security | More intuitive term |
| "NHI Lifecycle" | "Machine Identity Lifecycle" | Identity | Use business-friendly term |
| "Agents" | "AI Agents and Automations" | Agents | Clarify scope |
| "Attestations" | "Trust Signals" | Identity | Simplify concept |
| "Constraints" | "Execution Rules" | (Technical) | More intuitive |
| "Connectors" | "Business System Integrations" | Marketplace | Clarify purpose |

---

## End of UX Routing Map

This document provides the roadmap for consolidating, reorganizing, and creating UI surfaces to align with the FrontDesk platform structure.

Next steps:
1. Implement consolidation (delete duplicates, merge similar pages)
2. Move pages to new platform areas in navigation
3. Update labels and messaging
4. Create missing pages as backends are ready
5. Test navigation usability with target personas
