# FrontDesk Capability Placement Model

## Document Purpose

This document inventories all FrontDesk capabilities discovered across TTP Protocol, Runtime Authority (RAP), SCIM-RE, FrontDesk v001, and verifiedtrust-nova baseline. Each capability is classified into one of 12 platform areas, mapped to backend services, and assessed for customer value, implementation status, and next actions.

---

## Platform Areas (12 Total)

1. **FrontDesk Runtime Core** - Internal enforcement foundation
2. **FrontDesk Workspace** - Business user experience
3. **FrontDesk Control** - Admin, security, compliance control surface
4. **Agent & Automation Center** - AI agents, automations, workflows
5. **Identity Governance** - Human and non-human identity lifecycle
6. **Cloud & CI/CD Governance** - Cloud, DevOps, infrastructure governance
7. **Cost & Revenue Intelligence** - FinOps, cost controls, business value
8. **Compliance & Evidence Vault** - Receipts, audit, compliance, evidence
9. **Security Intelligence** - Credentials, threats, risk, trust graph
10. **Operations & Remediation** - ITSM, diagnostics, runbooks
11. **Connector Marketplace** - Integrations, SaaS connectors, APIs
12. **Admin, Billing & Deployment** - Commercial, subscription, marketplace

---

## Capability Inventory

### 1. RUNTIME AUTHORITY DECISIONS

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Authorization decision engine | runtime-authority | `src/engine/authorizeEngine.mjs` | A | Runtime Core | Runtime Authority Service | Core execution governance | Implemented |
| Reauthorization flow | runtime-authority | `src/routes/runtime.mjs` | A | Runtime Core | Runtime Authority Service | Continuous trust evaluation | Implemented |
| Revocation endpoint | runtime-authority | `src/routes/runtime.mjs` | A | Runtime Core | Runtime Authority Service | Immediate access blocking | Implemented |
| Decision vocabulary (ALLOW/DENY/THROTTLE/STEP_UP/ESCALATE) | runtime-authority | `src/engine/` | A | Runtime Core | Runtime Authority Service | Semantic decision enforcement | Implemented |
| Trust decay model | runtime-authority | `src/engine/trust.mjs` | A | Runtime Core | Runtime Authority Service | Time-based confidence degradation | Implemented |
| Trust zone mapping | runtime-authority | `src/engine/` | A | Runtime Core | Runtime Authority Service | Visual trust posture clarity | Implemented |
| Receipt generation | runtime-authority | `src/receipts/receiptService.mjs` | A | Runtime Core | Receipt Service | Cryptographic proof of decision | Implemented |
| Receipt signing | runtime-authority | `src/receipts/signer.mjs` | A | Runtime Core | Receipt Service | Signed evidence for audit | Implemented |
| Receipt verification | runtime-authority | `src/receipts/` | A | Runtime Core | Receipt Service | Trust chain validation | Implemented |
| Policy constraint evaluation | runtime-authority | `src/policy/constraints.mjs` | A | Runtime Core | Policy Engine Service | Action-level policy enforcement | Implemented |
| Rate limiting on authorization | runtime-authority | `src/routes/runtime.mjs` | A | Runtime Core | Runtime Authority Service | DDoS and abuse prevention | Implemented |
| Idempotency key support | runtime-authority | `src/routes/runtime.mjs` | A | Runtime Core | Runtime Authority Service | Duplicate request handling | Implemented |

### 2. IDENTITY AND GRANT STATE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Workload identity provisioning | scim-re | `schemas/WorkloadIdentity.schema.json` | B | Identity Governance | NHI Lifecycle Service | Non-human entity lifecycle | Schematized |
| Authority grant lifecycle | scim-re | `schemas/AuthorityGrant.schema.json` | B | Identity Governance | Identity Intelligence Service | Scoped execution rights | Schematized |
| Attestation collection | scim-re | `schemas/Attestation.schema.json` | A | Identity Governance | NHI Lifecycle Service | Trust signal collection | Implemented |
| Human identity state query | runtime-authority | `src/routes/state.mjs` | B | Identity Governance | Identity Intelligence Service | Active human identity lookup | Stubbed |
| Service account discovery | runtime-authority | `src/routes/state.mjs` | B | Identity Governance | Identity Intelligence Service | Non-human identity inventory | Stubbed |
| Identity risk scoring | verifiedtrust-nova | Pages: IdentityRiskScoring.jsx | D | Identity Governance | Identity Intelligence Service | Risk-based access decisions | UI only |
| Effort score analytics | verifiedtrust-nova | Pages: IdentityInsights.jsx | D | Identity Governance | Identity Intelligence Service | Effort decay monitoring | UI only |
| Ghost account detection | verifiedtrust-nova | Pages: Identities.jsx | D | Identity Governance | Identity Intelligence Service | Dormant account discovery | UI only |
| Machine identity governance | frontdesk-ui | Pages: MachineIdentityLifecycle.tsx | C | Identity Governance | NHI Lifecycle Service | Service principal lifecycle | UI scaffolded |
| Managed identity visibility | verifiedtrust-nova | Pages: MachineIdentityOverview.jsx | D | Identity Governance | Identity Intelligence Service | Azure managed identity tracking | UI only |
| Passwordless adoption tracking | verifiedtrust-nova | Pages: IdentityThreatWall.jsx | D | Identity Governance | Identity Intelligence Service | Passwordless signal monitoring | UI only |
| MFA adoption tracking | verifiedtrust-nova | Pages: IdentityThreatWall.jsx | D | Identity Governance | Identity Intelligence Service | Multi-factor signal monitoring | UI only |
| Privileged access monitoring | verifiedtrust-nova | Pages: IdentityDetails.jsx | D | Identity Governance | Identity Intelligence Service | High-risk identity tracking | UI only |
| JIT (Just-In-Time) access analysis | frontdesk-ui | Pages: JITAccess.tsx | D | Identity Governance | Identity Intelligence Service | Temporary elevated access tracking | UI only |
| Access certification | frontdesk-ui | Pages: AccessCertification.tsx | D | Identity Governance | Identity Intelligence Service | Periodic access reviews | UI only |

### 3. BUSINESS EXECUTION AND OUTCOMES

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Revenue execution dashboard | frontdesk-ui | Pages: RevenueDashboard.tsx | C | Workspace | Business Outcome Service | Real-time revenue impact visibility | UI scaffolded |
| Business goal tracking | frontdesk-ui | Pages: MissionBuilder.tsx | C | Workspace | Business Outcome Service | Outcome-driven agent execution | UI scaffolded |
| Recommended actions | frontdesk-ui | Pages: Overview.tsx | C | Workspace | Recommendation Service | AI-suggested next steps | UI scaffolded |
| Agent-assisted business actions | frontdesk-ui | Pages: AgentFactory.tsx | C | Workspace | Agent Governance Service | Governed business automation | UI scaffolded |
| Recent outcomes display | frontdesk-ui | Pages: Overview.tsx | C | Workspace | Business Outcome Service | Recent action results | UI scaffolded |
| Active agents and workflows | frontdesk-ui | Pages: Overview.tsx | C | Workspace | Agent Governance Service | Live execution status | UI scaffolded |
| Pending approvals (business user) | frontdesk-ui | Pages: StepUpQueue.tsx | C | Workspace | Recommendation Service | Human-in-loop approvals | UI scaffolded |
| Revenue impact tracking | verifiedtrust-nova | Pages: Analysis.jsx | D | Workspace | Business Outcome Service | Business value linkage | UI only |
| Business asset provenance | frontdesk-ui | Pages: Compliance.tsx | C | Workspace | Compliance Evidence Service | Change history with proof | UI scaffolded |

### 4. AGENT REGISTRATION AND GOVERNANCE

| Capability | Repo | Current Location | Status | Platform Area | Agent & Automation | Agent Governance Service | Foundational agent lifecycle | Implementation |
|---|---|---|---|---|---|---|---|
| Agent factory wizard | frontdesk-ui | Pages: AgentFactory.tsx | C | Agent & Automation | Agent Governance Service | Step-by-step agent creation | UI scaffolded |
| Secure agent functions | verifiedtrust-nova | Pages: Agent365.jsx | D | Agent & Automation | Agent Governance Service | FunctionCalling behind RAP | UI only |
| Agent capability boundaries | frontdesk-ui | Pages: AgentFactory.tsx | C | Agent & Automation | Agent Governance Service | Scoped agent permissions | UI scaffolded |
| Agent privilege management | verifiedtrust-nova | Pages: AgentPrivilegeManager.jsx | D | Agent & Automation | Agent Governance Service | Fine-grained agent RBAC | UI only |
| Microsoft Copilot interception | verifiedtrust-nova | Pages: CopilotInterception.jsx | D | Agent & Automation | Agent Governance Service | Copilot action governance | UI only |
| Azure AI Foundry agent support | verifiedtrust-nova | Pages: Agent365.jsx | D | Agent & Automation | Agent Governance Service | Azure-native agent hosting | UI only |
| OpenClaw support | verifiedtrust-nova | Pages: OpenClaw.jsx | D | Agent & Automation | Agent Governance Service | OpenClaw agent framework | UI only |
| LangChain governance | frontdesk-ui | Pages: AgentFactory.tsx | C | Agent & Automation | Agent Governance Service | LangChain agent control | UI scaffolded |
| Agent message evaluation | verifiedtrust-nova | Pages: SecurityAI.jsx | D | Agent & Automation | Agent Governance Service | Message safety and compliance | UI only |
| Guardrail evaluation | verifiedtrust-nova | Pages: SecurityAI.jsx | D | Agent & Automation | Agent Governance Service | Safety constraint checking | UI only |
| Agent approval queues | frontdesk-ui | Pages: StepUpQueue.tsx | C | Agent & Automation | Agent Governance Service | Step-up agent action review | UI scaffolded |
| Agent packs | verifiedtrust-nova | Pages: Capabilities.jsx | D | Connector Marketplace | Marketplace Connector Gateway | Pre-packaged agent templates | UI only |
| Workflow execution | frontdesk-ui | Pages: RuntimeGovernance.tsx | C | Agent & Automation | Agent Governance Service | Multi-step workflow governance | UI scaffolded |
| Policy preview for agents | verifiedtrust-nova | Pages: PolicyEngine.jsx | D | Control | Policy Engine Service | Dry-run agent authorization | UI only |
| Runtime activity monitoring | frontdesk-ui | Pages: Overview.tsx | C | Agent & Automation | Agent Governance Service | Live agent execution tracking | UI scaffolded |

### 5. APPROVAL AND STEP-UP WORKFLOWS

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Step-up challenge initiation | runtime-authority | `src/routes/runtime.mjs` | A | Runtime Core | Runtime Authority Service | Trigger stronger verification | Implemented |
| Step-up queue management | frontdesk-ui | Pages: StepUpQueue.tsx | C | Workspace | Recommendation Service | Pending approval visibility | UI scaffolded |
| Approval workflow configuration | frontdesk-ui | Pages: Settings.tsx | C | Control | Policy Engine Service | Approver role definition | UI scaffolded |
| Multi-level approval chains | verifiedtrust-nova | Pages: Automation.jsx | D | Control | Policy Engine Service | Escalating approval paths | UI only |
| MFA challenge handling | verifiedtrust-nova | Pages: SecurityAI.jsx | D | Runtime Core | Runtime Authority Service | Multi-factor verification gate | UI only |
| Escalation routing | runtime-authority | `src/routes/runtime.mjs` | C | Runtime Core | Runtime Authority Service | Route to approver queue | Stubbed |

### 6. CLOUD AND CI/CD GOVERNANCE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Azure DevOps pipeline evaluation | ttp-protocol | Apps: github-action-gate-demo | B | Cloud & CI/CD | CI/CD Governance Service | Pipeline action authorization | Demo scaffolded |
| GitHub Actions governance | ttp-protocol | Apps: github-action-gate-demo | B | Cloud & CI/CD | CI/CD Governance Service | Workflow authorization | Demo scaffolded |
| CI/CD protected action evaluation | verifiedtrust-nova | Pages: Pipeline.jsx | D | Cloud & CI/CD | CI/CD Governance Service | Sensitive pipeline step control | UI only |
| Terraform validation | verifiedtrust-nova | Pages: LandingZones.jsx | D | Control | Cloud Governance Service | IaC compliance checking | UI only |
| Bicep validation | verifiedtrust-nova | Pages: LandingZones.jsx | D | Control | Cloud Governance Service | Azure ARM template validation | UI only |
| Landing zone validation | verifiedtrust-nova | Pages: LandingZones.jsx | D | Cloud & CI/CD | Cloud Governance Service | Azure LZ compliance | UI only |
| Multi-cloud landing zone validation | verifiedtrust-nova | Pages: MultiCloud.jsx | D | Cloud & CI/CD | Cloud Governance Service | Cross-cloud LZ governance | UI only |
| Pipeline approval queue | verifiedtrust-nova | Pages: Pipeline.jsx | D | Workspace | CI/CD Governance Service | Pending pipeline approvals | UI only |
| Pipeline simulation | verifiedtrust-nova | Pages: Pipeline.jsx | D | Control | CI/CD Governance Service | Dry-run pipeline execution | UI only |
| Pipeline command center | verifiedtrust-nova | Pages: Pipeline.jsx | D | Cloud & CI/CD | CI/CD Governance Service | Pipeline execution dashboard | UI only |
| Protected deployment actions | verifiedtrust-nova | Pages: Pipeline.jsx | D | Control | CI/CD Governance Service | Gated deployment enforcement | UI only |
| Cloud provisioning governance | verifiedtrust-nova | Pages: CloudProvisioning.jsx | D | Cloud & CI/CD | Cloud Governance Service | Resource creation controls | UI only |
| Azure resource discovery | verifiedtrust-nova | Pages: CloudResources.jsx | D | Cloud & CI/CD | Cloud Governance Service | Inventory of Azure resources | UI only |
| Azure application metrics | verifiedtrust-nova | Pages: CloudResources.jsx | D | Operations | Cloud Governance Service | App performance monitoring | UI only |
| Cloud resource details | verifiedtrust-nova | Pages: CloudResources.jsx | D | Control | Cloud Governance Service | Resource property explorer | UI only |
| Resource dependency mapping | verifiedtrust-nova | Pages: CloudResources.jsx | D | Control | Cloud Governance Service | Resource relationship graph | UI only |
| AWS Well-Architected review | verifiedtrust-nova | Pages: AWSWellArchitected.jsx | D | Cloud & CI/CD | Cloud Governance Service | AWS resource validation | UI only |

### 7. COST AND REVENUE INTELLIGENCE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Azure cost fetching | verifiedtrust-nova | Pages: CloudOptimization.jsx | D | Cost & Revenue | Cost Intelligence Service | Real-time cost data | UI only |
| Identity-cost correlation | verifiedtrust-nova | Pages: MachineCostAttribution.jsx | D | Cost & Revenue | Cost Intelligence Service | Cost to identity mapping | UI only |
| Cloud cost attribution | verifiedtrust-nova | Pages: Analysis.jsx | D | Cost & Revenue | Cost Intelligence Service | Resource cost assignment | UI only |
| Machine identity cost attribution | verifiedtrust-nova | Pages: MachineCostAttribution.jsx | D | Cost & Revenue | Cost Intelligence Service | NHI-to-cost tracking | UI only |
| Showback reporting | verifiedtrust-nova | Pages: Billing.jsx | D | Cost & Revenue | Marketplace Billing Service | Cost visibility reporting | UI only |
| Chargeback reporting | verifiedtrust-nova | Pages: Billing.jsx | D | Cost & Revenue | Marketplace Billing Service | Cost allocation billing | UI only |
| Budget governance | verifiedtrust-nova | Pages: MachinePolicies.jsx | D | Control | Policy Engine Service | Spending limit enforcement | UI only |
| Commitment coverage analysis | verifiedtrust-nova | Pages: CloudOptimization.jsx | D | Cost & Revenue | Cost Intelligence Service | RI/SavingsPlan coverage | UI only |
| Unit economics tracking | verifiedtrust-nova | Pages: Analysis.jsx | D | Cost & Revenue | Business Outcome Service | Cost per unit of work | UI only |
| Forecasting | verifiedtrust-nova | Pages: Analysis.jsx | D | Cost & Revenue | Cost Intelligence Service | Projected spending | UI only |
| Rightsizing recommendations | verifiedtrust-nova | Pages: CloudOptimization.jsx | D | Cost & Revenue | Cost Intelligence Service | VM/service optimization | UI only |
| Idle resource detection | verifiedtrust-nova | Pages: CloudOptimization.jsx | D | Cost & Revenue | Cost Intelligence Service | Unused resource discovery | UI only |
| Schedule optimization | verifiedtrust-nova | Pages: CloudOptimization.jsx | D | Cost & Revenue | Cost Intelligence Service | Usage-based scheduling | UI only |
| Savings tracking | verifiedtrust-nova | Pages: CloudOptimization.jsx | D | Cost & Revenue | Cost Intelligence Service | Realized cost reductions | UI only |
| Revenue impact tracking | verifiedtrust-nova | Pages: Analysis.jsx | D | Cost & Revenue | Business Outcome Service | Business value measurement | UI only |

### 8. COMPLIANCE AND EVIDENCE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Execution receipt storage | runtime-authority | `src/receipts/` | A | Compliance & Evidence | Receipt Service | Durable proof records | Implemented |
| Execution receipt retrieval | runtime-authority | `src/routes/receipts.mjs` | A | Compliance & Evidence | Receipt Service | Receipt audit access | Implemented |
| Receipt export to PDF | verifiedtrust-nova | Pages: ExecutionReceipts.jsx | D | Compliance & Evidence | Compliance Evidence Service | Downloadable evidence | UI only |
| Receipt verification | runtime-authority | `src/receipts/` | A | Compliance & Evidence | Receipt Service | Chain-of-custody validation | Implemented |
| Compliance checks | verifiedtrust-nova | Pages: Compliance.jsx | D | Compliance & Evidence | Compliance Evidence Service | Policy compliance assessment | UI only |
| Compliance reports | verifiedtrust-nova | Pages: ComplianceReports.jsx | D | Compliance & Evidence | Compliance Evidence Service | Regulatory reporting | UI only |
| Audit reports | verifiedtrust-nova | Pages: AuditReports.jsx | D | Compliance & Evidence | Compliance Evidence Service | Governance audit trails | UI only |
| Framework mapping (SOC 2, ISO 27001, HIPAA, SOX, GDPR, EU AI Act, FFIEC, CMMC, NIST 800-171) | verifiedtrust-nova | Pages: Compliance.jsx, ComplianceReports.jsx | D | Compliance & Evidence | Compliance Evidence Service | Multi-framework evidence alignment | UI only |
| Evidence collection | verifiedtrust-nova | Pages: ExecutionReceipts.jsx | D | Compliance & Evidence | Compliance Evidence Service | Automated evidence gathering | UI only |
| Evidence export | verifiedtrust-nova | Pages: ExecutionReceipts.jsx | D | Compliance & Evidence | Compliance Evidence Service | Evidence portability | UI only |
| Governance trace | frontdesk-ui | Pages: AdminDiagnostics.tsx | C | Compliance & Evidence | Compliance Evidence Service | Decision audit trail | UI scaffolded |
| Proof chain verification | runtime-authority | `src/receipts/` | A | Compliance & Evidence | Receipt Service | Receipt hash chain validation | Implemented |
| Cryptographic proof generation | runtime-authority | `src/receipts/` | A | Compliance & Evidence | Receipt Service | Signed proof artifacts | Implemented |
| Data classification | verifiedtrust-nova | Pages: DataClassification.jsx | D | Control | Compliance Evidence Service | Information sensitivity labeling | UI only |

### 9. SECURITY INTELLIGENCE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Secret scanning | verifiedtrust-nova | Pages: SecretScanner.jsx, ScanResults.jsx | D | Security Intelligence | Security Intelligence Service | Credential leak detection | UI only |
| Machine credential scanning | verifiedtrust-nova | Pages: MachineCredentials.jsx | D | Security Intelligence | Security Intelligence Service | Service account credential discovery | UI only |
| Credential rotation tracking | verifiedtrust-nova | Pages: MachineCredentials.jsx | D | Security Intelligence | Security Intelligence Service | Secret freshness monitoring | UI only |
| Privilege escalation detection | verifiedtrust-nova | Pages: AttackPaths.jsx | D | Security Intelligence | Security Intelligence Service | Unauthorized elevation discovery | UI only |
| Behavioral anomaly detection | verifiedtrust-nova | Pages: AnomalyDashboard.jsx | D | Security Intelligence | Security Intelligence Service | Unusual activity flagging | UI only |
| Trust graph visualization | frontdesk-ui | Pages: TrustGraph.tsx | C | Security Intelligence | Security Intelligence Service | Trust relationship mapping | UI scaffolded |
| Attack path analysis | frontdesk-ui | Pages: AttackPaths.tsx | C | Security Intelligence | Security Intelligence Service | Exploit path discovery | UI scaffolded |
| Trust-based segmentation | verifiedtrust-nova | Pages: TrustEnforcer.jsx | D | Control | Security Intelligence Service | Network isolation via trust | UI only |
| Identity threat wall | frontdesk-ui | Pages: IdentityRiskScoring.tsx | C | Security Intelligence | Security Intelligence Service | High-risk identity blocking | UI scaffolded |
| Threat wall | verifiedtrust-nova | Pages: SecurityDashboard.jsx | D | Security Intelligence | Security Intelligence Service | Threat-based access control | UI only |
| Credential risk scoring | verifiedtrust-nova | Pages: MachineCredentials.jsx | D | Security Intelligence | Security Intelligence Service | Secret exposure assessment | UI only |
| Security findings dashboard | verifiedtrust-nova | Pages: SecurityDashboard.jsx | D | Security Intelligence | Security Intelligence Service | Aggregate security events | UI only |
| Proof-of-effort signal | runtime-authority | `src/engine/trust.mjs` | B | Security Intelligence | Security Intelligence Service | Attestation-backed trust | Implemented |

### 10. OPERATIONS AND REMEDIATION

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| ITSM ticket sync | verifiedtrust-nova | Pages: ITSMIntegrations.jsx, TicketIntegrations.jsx | D | Operations | ITSM / Remediation Service | Incident bidirectional sync | UI only |
| ITSM ticket creation | verifiedtrust-nova | Pages: ITSMIntegrations.jsx | D | Operations | ITSM / Remediation Service | Auto-create incidents | UI only |
| Remediation ticket creation | verifiedtrust-nova | Pages: TicketIntegrations.jsx | D | Operations | ITSM / Remediation Service | Automated fix ticketing | UI only |
| Ticket integrations | verifiedtrust-nova | Pages: TicketIntegrations.jsx | D | Operations | ITSM / Remediation Service | Third-party ticket systems | UI only |
| Support workflows | verifiedtrust-nova | Pages: Support.jsx | D | Admin & Deployment | ITSM / Remediation Service | Customer support routing | UI only |
| Status page | verifiedtrust-nova | Pages: StatusPage.jsx | D | Operations | ITSM / Remediation Service | Platform health visibility | UI only |
| Runtime diagnostics | frontdesk-ui | Pages: AdminDiagnostics.tsx | C | Operations | Runtime Authority Service | Decision engine troubleshooting | UI scaffolded |
| Receipt debugging | frontdesk-ui | Pages: ReceiptDetail.tsx | C | Operations | Receipt Service | Receipt inspection tooling | UI scaffolded |
| Receipt verification debugging | frontdesk-ui | Pages: Receipts.tsx | C | Operations | Receipt Service | Proof chain troubleshooting | UI scaffolded |
| Operational runbooks | verifiedtrust-nova | Pages: HelpDocs.jsx | D | Operations | ITSM / Remediation Service | Runbook documentation | UI only |
| Platform health dashboard | verifiedtrust-nova | Pages: Dashboard.jsx, Overview.jsx | C | Operations | Runtime Authority Service | Service status monitoring | UI scaffolded |
| Incident history | verifiedtrust-nova | Pages: Dashboard.jsx | D | Operations | ITSM / Remediation Service | Historical incident tracking | UI only |

### 11. CONNECTOR MARKETPLACE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Connector marketplace UI | frontdesk-ui | Pages: ConnectorMarketplace.tsx | C | Connector Marketplace | Marketplace Connector Gateway | Browseable connector catalog | UI scaffolded |
| Zoho connector | frontdesk-v001 | docs/pilot-launch | B | Connector Marketplace | Marketplace Connector Gateway | CRM integration | Pilot demo |
| TalentGenius connector | frontdesk-v001 | docs/pilot-launch | B | Connector Marketplace | Marketplace Connector Gateway | Recruitment integration | Pilot demo |
| Salesforce integration | verifiedtrust-nova | Pages: Integrations.jsx | D | Connector Marketplace | Marketplace Connector Gateway | CRM governance | UI only |
| ServiceNow integration | verifiedtrust-nova | Pages: ITSMIntegrations.jsx | D | Connector Marketplace | Marketplace Connector Gateway | ITSM ticketing | UI only |
| Workday integration | verifiedtrust-nova | Pages: Integrations.jsx | D | Connector Marketplace | Marketplace Connector Gateway | HCM integration | UI only |
| Microsoft Copilot integration | verifiedtrust-nova | Pages: CopilotInterception.jsx | D | Connector Marketplace | Marketplace Connector Gateway | Copilot plugin model | UI only |
| Azure AI Foundry integration | verifiedtrust-nova | Pages: Agent365.jsx | D | Connector Marketplace | Marketplace Connector Gateway | Foundry agent hosting | UI only |
| GitHub integration | ttp-protocol | Apps: github-action-gate-demo | B | Connector Marketplace | Marketplace Connector Gateway | GitHub Actions gate | Demo scaffolded |
| Azure DevOps integration | ttp-protocol | Apps: attestation-service | B | Connector Marketplace | Marketplace Connector Gateway | Pipeline governance | Demo scaffolded |
| AWS identity discovery connector | verifiedtrust-nova | Pages: MultiCloud.jsx | D | Connector Marketplace | Marketplace Connector Gateway | AWS identity inventory | UI only |
| GCP identity discovery connector | verifiedtrust-nova | Pages: MultiCloud.jsx | D | Connector Marketplace | Marketplace Connector Gateway | GCP identity inventory | UI only |
| Azure resource discovery connector | verifiedtrust-nova | Pages: CloudResources.jsx | D | Connector Marketplace | Marketplace Connector Gateway | Azure resource inventory | UI only |
| Identity source connectors | scim-re | docs/providers | D | Connector Marketplace | Marketplace Connector Gateway | Directory connectors | Documented |
| API connector framework | verifiedtrust-nova | Pages: Integrations.jsx | D | Connector Marketplace | Marketplace Connector Gateway | Generic API binding | UI only |

### 12. ADMIN, BILLING, AND DEPLOYMENT

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Onboarding wizard | frontdesk-ui | Pages: Onboarding.tsx | C | Admin & Deployment | Marketplace Billing Service | First-run experience | UI scaffolded |
| Customer portal | frontdesk-ui | Pages: CustomerPortal.tsx | C | Admin & Deployment | Marketplace Billing Service | Customer management hub | UI scaffolded |
| Pricing page | verifiedtrust-nova | Pages: Pricing.jsx | D | Admin & Deployment | Marketplace Billing Service | Product pricing display | UI only |
| Billing dashboard | verifiedtrust-nova | Pages: Billing.jsx | D | Admin & Deployment | Marketplace Billing Service | Usage and billing summary | UI only |
| Subscription management | verifiedtrust-nova | Pages: Subscription.jsx | D | Admin & Deployment | Marketplace Billing Service | Subscription controls | UI only |
| Customer support portal | verifiedtrust-nova | Pages: Support.jsx | D | Admin & Deployment | Marketplace Billing Service | Support ticketing | UI only |
| Help documentation | verifiedtrust-nova | Pages: HelpDocs.jsx | D | Admin & Deployment | Marketplace Billing Service | Knowledge base | UI only |
| Terms of Service | verifiedtrust-nova | Pages: TermsOfService.jsx | D | Admin & Deployment | Marketplace Billing Service | Legal agreements | UI only |
| Privacy Policy | verifiedtrust-nova | Pages: PrivacyPolicy.jsx | D | Admin & Deployment | Marketplace Billing Service | Privacy disclosures | UI only |
| Agent packs | verifiedtrust-nova | Pages: Capabilities.jsx, AgentPacks in frontdesk-ui | D | Connector Marketplace | Marketplace Billing Service | Pre-configured agent templates | UI only |
| Deployment mode selection | frontdesk-ui | Pages: Settings.tsx | C | Control | Deployment Manager | SaaS vs hosted vs on-prem | UI scaffolded |
| Azure Marketplace readiness | docs/marketplace | - | E | Admin & Deployment | Deployment Manager | Azure Marketplace listing | Not started |
| Customer-owned Azure deployment | frontdesk-v001 | ops/ (Bicep scaffolds) | D | Admin & Deployment | Deployment Manager | Bicep IaC for customer Azure | Partial |
| On-prem / sovereign deployment | docs/ | - | E | Admin & Deployment | Deployment Manager | Self-hosted option | Planned |
| Managed service deployment | docs/ | - | E | Admin & Deployment | Deployment Manager | Third-party hosting | Planned |

### 13. TRUST AND PROOF INFRASTRUCTURE (TTP PROTOCOL)

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Trust expression semantics | ttp-protocol | `spec/ttp-language.md` | B | Runtime Core | Runtime Authority Service | Trust proof vocabulary | Documented |
| Effort-based trust scoring | ttp-protocol | `spec/` | B | Security Intelligence | Security Intelligence Service | Effort decay model | Documented |
| Proof chaining | ttp-protocol | `spec/` | B | Compliance & Evidence | Receipt Service | Cryptographic proof chain | Documented |
| Delegation and grant semantics | ttp-protocol | `spec/` | B | Runtime Core | Runtime Authority Service | Trust delegation model | Documented |
| Attestation types | ttp-protocol | `spec/` | B | Identity Governance | NHI Lifecycle Service | Verifiable claims | Documented |

### 14. PROTOCOL AND SCHEMA DEFINITIONS

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| Authorization Request schema | frontdesk-v001 | `spec/schemas/authorization-request.schema.json` | A | Runtime Core | Runtime Authority Service | Request contract | Implemented |
| Authorization Decision schema | frontdesk-v001 | `spec/schemas/authorization-decision.schema.json` | A | Runtime Core | Runtime Authority Service | Decision contract | Implemented |
| Execution Receipt schema | frontdesk-v001 + scim-re | `spec/schemas/execution-receipt.schema.json` | A | Compliance & Evidence | Receipt Service | Proof format | Implemented |
| Reauthorization Request schema | frontdesk-v001 | `spec/schemas/reauthorization-request.schema.json` | A | Runtime Core | Runtime Authority Service | Step-up contract | Implemented |
| WorkloadIdentity schema | scim-re | `schemas/WorkloadIdentity.schema.json` | B | Identity Governance | NHI Lifecycle Service | Non-human entity model | Schematized |
| AuthorityGrant schema | scim-re | `schemas/AuthorityGrant.schema.json` | B | Identity Governance | Identity Intelligence Service | Permission model | Schematized |
| Attestation schema | scim-re | `schemas/Attestation.schema.json` | B | Identity Governance | NHI Lifecycle Service | Trust signal model | Schematized |

### 15. TESTING AND DEMOS

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| FrontDesk command center demo | frontdesk-ui | Pages: Overview.tsx + mockData | C | Workspace | All services | Pilot readiness demo | UI scaffolded |
| GitHub Actions gate demo | ttp-protocol | Apps: github-action-gate-demo | B | Cloud & CI/CD | CI/CD Governance Service | CI/CD integration demo | Implemented |
| Zoho + TalentGenius pilot flow | frontdesk-v001 | docs/pilot-launch | B | Connector Marketplace | Marketplace Connector Gateway | Revenue execution pilot | Documented |
| Happy path scenario | frontdesk-ui | app.js | B | Runtime Core | Runtime Authority Service | Basic authorization demo | Implemented |
| High-risk scenario | frontdesk-ui | app.js | B | Runtime Core | Runtime Authority Service | Step-up authorization demo | Implemented |

### 16. BACKEND SERVICE INFRASTRUCTURE

| Capability | Repo | Current Location | Status | Platform Area | Backend Service | Customer Value | Implementation |
|---|---|---|---|---|---|---|---|
| HTTP server foundation | runtime-authority + frontdesk-v001 | `src/server.mjs`, `services/*/app.py` | A | Runtime Core | All | Network transport | Implemented |
| Rate limiting | runtime-authority | `src/middleware/` | A | Runtime Core | Runtime Authority Service | Abuse prevention | Implemented |
| CORS support | runtime-authority + frontdesk-v001 | `src/server.mjs`, `services/*/` | A | Runtime Core | All | Cross-origin requests | Implemented |
| Error handling | runtime-authority + frontdesk-v001 | Various | A | Operations | All | Error response contracts | Implemented |
| Logging scaffold | runtime-authority | `src/` | B | Operations | All | Structured logging foundation | Partial |
| Metrics scaffold | runtime-authority | `src/` | E | Operations | All | Service metrics | Planned |
| Health check endpoints | runtime-authority | `src/routes/health.mjs` | A | Operations | All | Liveness/readiness probes | Implemented |

---

## Implementation Status Scale

- **A**: Implemented and working
- **B**: UI exists or documented but backend is stubbed/mocked
- **C**: Function exists but not wired into product UX
- **D**: Documented but not implemented
- **E**: Missing but required
- **F**: Duplicated, fragmented, or needs consolidation
- **G**: Obsolete or should be deprecated

---

## Deployment Model Support

- **Hosted SaaS**: BlockSiFr-managed multi-tenant
- **Customer Azure**: Customer-owned Azure subscription
- **On-Prem / Sovereign**: Self-hosted or government cloud
- **Managed Service**: Third-party managed
- **All**: Supported in all deployment models
- **Not applicable**: Infrastructure-level component

---

## Receipt Requirements Scale

- **Required**: All protected actions must produce receipts
- **Required for protected actions only**: Sensitive actions only
- **Optional**: Can be generated but not mandatory
- **Not applicable**: Protocol layer
- **Unknown / needs decision**: TBD in design

---

## Platform Area Summary (Quick Reference)

| Platform Area | Capability Count | Implementation Status | Key Gap |
|---|---|---|---|
| Runtime Core | 12 | Mostly A | Distributed revocation, mTLS |
| Workspace | 9 | Mostly C | Backend service wiring |
| Control | 12 | Mostly D | Policy engine hardening |
| Agent & Automation | 14 | Mostly D | Framework integrations |
| Identity Governance | 14 | Mostly D | Discovery services |
| Cloud & CI/CD | 16 | Mostly D | Service integration |
| Cost & Revenue | 15 | Mostly D | Azure cost API integration |
| Compliance & Evidence | 13 | Mostly A/D | Framework mappers |
| Security Intelligence | 13 | Mostly D | Anomaly detection engine |
| Operations | 12 | Mostly C | Metrics and alerting |
| Connector Marketplace | 15 | Mostly D | SaaS connectors |
| Admin & Deployment | 15 | Mostly D | Marketplace packaging |

---

## Cross-Cutting Concerns

### By Buyer Persona

| Persona | Key Capabilities | Status |
|---|---|---|
| **Chief Revenue Officer** | Revenue tracking, business outcomes, ROI signals | C |
| **CTO / Platform Engineer** | Runtime governance, policy engine, multi-cloud | B/C |
| **CISO / Security** | Threat wall, credential scanning, compliance reports | D |
| **CFO / Finance** | Cost attribution, chargeback, forecasting | D |
| **Operations / Automation** | Agent governance, ITSM, remediation | D |
| **Compliance Officer** | Receipts, audit reports, framework mapping | A/D |
| **Cloud Architect** | Landing zone validation, resource governance | D |
| **Developer / Engineer** | Agent factory, SDK integration, policy preview | C |

### By Azure Dependency

| Service | Capabilities | Status |
|---|---|---|
| Microsoft Entra ID | Identity provisioning, group sync | B |
| Microsoft Graph | User/principal discovery | D |
| Azure API Management | Gateway policies, rate limiting | D |
| Azure Container Apps | Service hosting | B |
| Azure Functions | Serverless agent execution | D |
| Azure Key Vault | Credential rotation, secret storage | D |
| Azure Monitor | Metrics, alerts, diagnostics | D |
| Azure Policy | Compliance enforcement | D |
| Defender for Cloud | Security findings | D |
| Azure Lighthouse | Managed service provisioning | E |

### By Marketplace Relevance

| Capability | ISV-Relevant | Marketplace Impact | Status |
|---|---|---|---|
| Receipt generation and verification | **HIGH** | Proof of governance for customers | A |
| Agent factory and governance | **HIGH** | Core SaaS differentiator | C |
| Runtime authorization decisions | **HIGH** | Foundational enforcement | A |
| Multi-cloud identity discovery | **MEDIUM** | Competitive advantage | D |
| Compliance framework mapping | **MEDIUM** | Enterprise buyer requirement | D |
| Cost attribution | **MEDIUM** | FinOps buyer appeal | D |
| Secret scanning and credentials | **LOW** | Hygiene, not primary | D |

---

## High-Risk Gaps

| Gap | Impact | Timeline | Notes |
|---|---|---|---|
| Policy engine service implementation | **CRITICAL** | P0 | Blocks all policy-driven authorization |
| Cloud and CI/CD integrations | **CRITICAL** | P1 | Required for pilot and GA |
| Agent governance backend | **CRITICAL** | P1 | Agent factory UI exists but backend is stubbed |
| Multi-cloud identity discovery | **HIGH** | P1 | Required for multi-cloud buyer adoption |
| Cost intelligence integration | **HIGH** | P2 | Required for Azure Marketplace ISV review |
| Compliance framework mappers | **HIGH** | P2 | Required for GA and audit-able compliance |
| ITSM and ticket integrations | **MEDIUM** | P2 | Required for enterprise operations |
| Marketplace and billing infrastructure | **MEDIUM** | P2 | Required for commercial launch |

---

## Recommended Next Actions

### By Capability Family

**1. Runtime Core (Highest Priority)**
- [ ] Implement distributed revocation service
- [ ] Add mTLS support for service-to-service calls
- [ ] Harden policy constraint evaluation
- [ ] Add metrics and structured logging

**2. Agent & Automation**
- [ ] Connect agent factory to backend service
- [ ] Implement agent framework integrations (LangChain, CrewAI, etc.)
- [ ] Add agent message evaluation and guardrails
- [ ] Implement workflow execution engine

**3. Identity Governance**
- [ ] Implement service account discovery for Azure and AWS
- [ ] Build identity risk scoring engine
- [ ] Add machine identity lifecycle management
- [ ] Implement access certification workflows

**4. Cloud & CI/CD**
- [ ] Build CI/CD governance service
- [ ] Integrate Azure DevOps and GitHub Actions
- [ ] Implement landing zone validation
- [ ] Add pipeline approval workflow

**5. Compliance & Evidence**
- [ ] Implement framework mappers (SOC 2, ISO 27001, HIPAA, etc.)
- [ ] Build compliance report generator
- [ ] Add audit report service
- [ ] Implement evidence export to PDF

---

## End of Capability Placement Model

This inventory provides the foundation for:
- Platform sitemap creation
- Service ownership mapping
- UX routing consolidation
- Customer language definition
- Backlog prioritization
