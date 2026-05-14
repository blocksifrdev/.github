# FrontDesk Azure Reference Architecture

## Purpose

Define the technical architecture for FrontDesk deployment on Azure. Covers all deployment models (SaaS, customer-owned Azure, on-prem, managed service), service topology, networking, security, and integration with Azure services.

---

## Executive Summary

FrontDesk is deployed on Azure using a microservices architecture with the following key characteristics:

- **Multi-deployment model:** BlockSiFr-hosted SaaS, customer-owned Azure subscriptions, on-prem/sovereign, and managed service offerings
- **Serverless-first:** Predominantly Container Apps with Functions for agent execution
- **Multi-tenant SaaS:** Azure Cosmos DB with logical partitioning by tenant
- **Security-first:** Managed HSM for signing keys, Private Link for egress, Entra ID for all auth
- **Compliance-ready:** Immutable audit trails, long-term archival, built-in evidence generation
- **High-availability:** 99.99% uptime SLA via geographic redundancy and failover

---

## Deployment Models

### Model 1: BlockSiFr-Hosted SaaS

**Target Audience:** Medium to large enterprises wanting managed service

**Topology:**
```
┌─────────────────────────────────────────────────────────────┐
│          Azure Subscription (BlockSiFr-Managed)             │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Production Environment (Multi-tenant)                       │
│  ├─ Primary Region: East US                                 │
│  ├─ Secondary Region: West Europe (DR)                      │
│  └─ All shared services and multi-tenant data               │
│                                                               │
│  Staging/Test Environments                                   │
│  ├─ Dev Region: West US                                     │
│  └─ Isolated tenant environments for testing                │
│                                                               │
└─────────────────────────────────────────────────────────────┘

Customer ─────(HTTPS/mTLS)───→ Azure Front Door
                              ↓
                        API Management (authn, rate limit)
                              ↓
                        Container Apps (services)
                              ↓
                        Cosmos DB (multi-tenant, partitioned)
```

**Azure Services Used:**
- Azure Container Apps (service hosting)
- Azure Cosmos DB (multi-tenant data store)
- Azure Database for PostgreSQL (audit ledger)
- Azure Managed HSM (FIPS 140-2 key material)
- Azure Key Vault (secrets, certificates)
- Azure Cache for Redis (policy/identity cache)
- Azure Blob Storage (receipt export, artifacts)
- Azure Archive Storage (7-year audit retention)
- Azure API Management (API gateway, rate limit, CORS)
- Azure Front Door (global load balancing, DDoS)
- Azure Event Hubs (event streaming)
- Azure Service Bus (async messaging)
- Azure Application Insights (observability)
- Azure Log Analytics (logs, KQL analysis)
- Azure Monitor (alerts, autoscaling)
- Azure Policy (infrastructure compliance)
- Private Link (private egress to customer systems)

**Networking:**
```
┌─ Public:
│  ├─ Azure Front Door (global entry point)
│  ├─ DDoS Protection Standard
│  └─ WAF rules (OWASP Top 10)
│
├─ Internal VNet (hub-spoke):
│  ├─ Hub VNet: Shared services, Private Link endpoints
│  ├─ Spoke VNet: Container Apps, databases
│  ├─ Service endpoints for Azure services
│  └─ Private Link for all PaaS services
│
└─ Egress:
   ├─ Private Link to customer systems
   ├─ Managed NAT Gateway for public egress
   └─ All traffic encrypted with TLS 1.3+
```

**Data Persistence:**
- **Hot (Cosmos DB):** 30-90 days (fast queries)
- **Warm (PostgreSQL):** 1-3 months (retention window)
- **Cold (Archive Storage):** 7+ years (regulatory minimum)
- **Backups:** Geo-redundant, hourly RPO, 30-day retention

**Disaster Recovery:**
- **RTO:** 15 minutes (East US → West Europe failover)
- **RPO:** <5 minutes (continuous replication)
- **Strategy:** Active-active in primary, passive standby in secondary

**Deployment:**
- **Kubernetes:** AKS (for larger deployments with multi-tenant isolation)
- **Container Apps:** Default for <1000 req/sec per tenant
- **Autoscaling:** KEDA rules (CPU, custom metrics, queue length)

**Security:**
- **Authentication:** Entra ID B2B for customer admins, OAuth 2.0 for API clients
- **Network:** NSGs, Private Link, VNet service endpoints
- **Encryption:** TLS 1.3+ for transit, AES-256 at rest
- **Keys:** Managed HSM (4-key quorum for receipt signing)
- **Compliance:** HIPAA, SOC 2, ISO 27001, PCI-DSS via Azure compliance manager

**Cost Model:**
- **Base:** $X/month for shared infrastructure
- **Per-Tenant:** $Y/month per decision tier or usage-based
- **Add-ons:** Agent packs, premium support, custom connectors

---

### Model 2: Customer-Owned Azure Subscription

**Target Audience:** Enterprises with existing Azure investments, data residency requirements

**Topology:**
```
┌─────────────────────────────────────────────────────────────┐
│    Customer Azure Subscription (Customer-Managed)            │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Deployed via Bicep (ARM templates)                          │
│  ├─ Resource Group: frontdesk-prod                          │
│  ├─ Region: Customer-selected (e.g., EU for GDPR)          │
│  └─ Customer owns and manages all resources                 │
│                                                               │
│  Services:                                                    │
│  ├─ Container Apps (compute)                                 │
│  ├─ PostgreSQL (audit ledger)                               │
│  ├─ Cosmos DB (receipts, state)                             │
│  ├─ Managed HSM (key material)                              │
│  ├─ Key Vault (secrets)                                     │
│  └─ Storage (archives)                                       │
│                                                               │
└─────────────────────────────────────────────────────────────┘

Customer Ops ─→ Azure Portal, Azure CLI, Bicep
               ↓
          Deploy FrontDesk (Bicep templates)
               ↓
          Customer-managed VNet, security, compliance
```

**Azure Services Deployed:**
- Container Apps (Runtime Authority, Policy Engine, etc.)
- Azure Database for PostgreSQL (audit log)
- Azure Cosmos DB (receipts, state)
- Azure Managed HSM (receipt signing)
- Azure Key Vault (secrets, tenant keys)
- Azure Cache for Redis (optional caching)
- Azure Blob Storage (receipt export)
- Azure Archive Storage (audit retention)
- Azure Application Insights (optional observability)
- Azure VNet (customer-specified networking)
- Private Link (optional, to customer systems)

**Networking:**
- Customer specifies VNet and subnets
- Customer manages NSGs and firewall rules
- Optional Private Link to FrontDesk SaaS API for federation
- Optional egress filtering via Azure Firewall
- Optional landing zone compliance via Azure Policy

**Data Persistence:**
- Customer owns and manages backups
- Backup cadence: Daily (configurable)
- Retention: Per customer policy (minimum 30 days)
- Data residency: Customer-controlled (e.g., EU, US)

**Disaster Recovery:**
- Customer manages secondary region replication
- Option 1: Enable Cosmos DB geo-replication (automatic)
- Option 2: Customer manages PostgreSQL read replicas
- Option 3: Backup to geo-redundant storage

**Deployment:**
- One-time deployment via `az deployment group create` with Bicep
- Bicep parameters control sizing, security, networking
- Customer responsible for resource monitoring and scaling
- Optional: Managed service for ongoing support (separate tier)

**Security:**
- Customer owns and controls all encryption keys
- Network isolation via customer VNet
- Managed Identity (customer-controlled)
- Optional: Entra ID integration with customer tenant
- Optional: Private Link to on-prem systems
- Customer responsibility: NSG rules, firewall, DLP policies

**Cost Model:**
- **License:** Annual or monthly FrontDesk license (fixed)
- **Infrastructure:** Customer pays Azure consumption
- **Support:** Optional managed service support (hourly fee)

**Bicep Template Structure:**
```
frontdesk-deployment/
├── main.bicep (entry point)
├── modules/
│   ├── container-apps.bicep (services)
│   ├── database.bicep (Cosmos DB, PostgreSQL)
│   ├── security.bicep (Managed HSM, Key Vault)
│   ├── storage.bicep (Blob, Archive)
│   ├── networking.bicep (VNet, NSGs, Private Link)
│   └── monitoring.bicep (App Insights, Log Analytics)
├── parameters.json (region, sizing, security controls)
└── README.md (deployment guide)
```

**Example Deployment:**
```bash
az group create --name frontdesk-prod --location northeurope
az deployment group create \
  --name frontdesk-deployment \
  --resource-group frontdesk-prod \
  --template-file main.bicep \
  --parameters parameters.json
```

---

### Model 3: On-Prem / Sovereign Cloud

**Target Audience:** Government, regulated industries, data sovereignty requirements

**Topology:**
```
┌─────────────────────────────────────────────────────────────┐
│            Customer On-Premises / Sovereign Cloud            │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  FrontDesk Services:                                          │
│  ├─ Runtime Authority Service (Kubernetes or VMs)            │
│  ├─ Policy Engine Service (Kubernetes or VMs)                │
│  ├─ Receipt Service (Kubernetes or VMs)                      │
│  └─ All other services (Kubernetes or Docker)                │
│                                                               │
│  Data Stores:                                                 │
│  ├─ PostgreSQL (audit ledger) - customer managed             │
│  ├─ MongoDB or equivalent (state, receipts) - customer owned │
│  ├─ File storage (archive) - customer managed                │
│  └─ Redis (cache) - customer managed                         │
│                                                               │
│  Integration:                                                 │
│  ├─ Certificate-based mTLS (service-to-service)             │
│  ├─ SAML or OpenID Connect (federated auth to Entra ID opt) │
│  └─ Isolated DNS (no external dependencies)                 │
│                                                               │
└─────────────────────────────────────────────────────────────┘

Customer Data ──(Encrypted Tunnel)──→ Customer On-Prem
               
Customer Ops ──→ Customer K8s cluster
             ├─→ kubectl deploy FrontDesk services
             ├─→ Manage PostgreSQL, MongoDB, Redis
             └─→ Configure firewalls, networking
```

**Deployment Options:**
1. **Kubernetes:** Helm charts for Kubernetes cluster
2. **Docker:** Docker Compose for smaller deployments
3. **VMs:** Systemd services on CentOS/RHEL (for legacy environments)

**Data Stores (Customer Responsibility):**
- PostgreSQL or equivalent (audit ledger)
- MongoDB or PostgreSQL JSONB (state and receipts)
- Redis or Memcached (optional, cache)
- File storage (local or NFS for archive)

**Networking:**
- Air-gapped (no external internet dependencies)
- mTLS for all service-to-service communication
- Isolated DNS (customer manages DNS and certificate authority)
- Optional: Secure tunnel to BlockSiFr for federated features

**Security:**
- Customer supplies TLS certificates (self-signed or internal CA)
- Customer manages RBAC (Kubernetes or PAM)
- Optional: Federal compliance (FedRAMP if applicable)
- Optional: FIPS-validated crypto module (HSM integration)

**Cost Model:**
- **License:** Per-deployment (one-time or annual)
- **Infrastructure:** Customer IT operations cost
- **Support:** Paid technical support for deployment and troubleshooting

**Helm Deployment Example:**
```bash
helm repo add frontdesk https://charts.frontdesk.io
helm repo update
helm install frontdesk-prod frontdesk/frontdesk-suite \
  --namespace frontdesk \
  --values customer-config.yaml \
  --set postgresql.host=postgres.internal \
  --set mongodb.host=mongo.internal
```

---

### Model 4: Managed Service (BlockSiFr-Managed Deployment)

**Target Audience:** Enterprises wanting SaaS benefits with on-prem data or hybrid cloud

**Topology:**
```
┌────────────────────────┐          ┌────────────────────────┐
│  BlockSiFr-Hosted SaaS │ ◄────────► Customer Private Cloud │
│  (Control Plane)       │ mTLS     │ (Data Plane)           │
└────────────────────────┘          └────────────────────────┘

BlockSiFr Manages:
├─ FrontDesk services (API, policy, receipts, etc.)
├─ Patching and updates
├─ Monitoring and alerting
└─ Support and technical assistance

Customer Maintains:
├─ Data stores (PostgreSQL, Cosmos DB)
├─ Networking and security
├─ Compliance and audit
└─ On-prem infrastructure
```

**Deployment:**
- BlockSiFr provides managed service SLA
- Customer provides infrastructure (Kubernetes or Azure resources)
- BlockSiFr manages FrontDesk service components
- Hybrid architecture: Control plane (SaaS) + Data plane (customer)

**Cost Model:**
- **Service fee:** Monthly managed service fee
- **Infrastructure:** Customer pays for their cloud/on-prem resources
- **Support:** Included in service fee

---

## Service-to-Azure Resource Mapping

### Runtime Authority Service → Azure Resources

```
Runtime Authority Service
│
├─ Hosting: Container Apps
│   ├─ 2+ replicas (High Availability)
│   ├─ Auto-scaling (1-20 replicas)
│   ├─ Min CPU: 0.5, Min Memory: 1GB
│   └─ Health probe: GET /healthz
│
├─ Configuration: Key Vault
│   ├─ Policy encryption keys
│   ├─ Tenant-specific secrets
│   └─ Service identity credentials
│
├─ Data Store: Cosmos DB (core)
│   ├─ Database: frontdesk-decisions
│   ├─ Container: decisions (partitioned by tenant_id)
│   ├─ TTL: 12 months
│   └─ Throughput: 10K RU/s (auto-scale)
│
├─ Cache: Redis
│   ├─ Policy cache (5min TTL)
│   ├─ Identity state cache (5min TTL)
│   ├─ Trust score cache (1min TTL)
│   └─ Max memory: 6GB
│
├─ Events: Event Hubs
│   ├─ Topic: authorization.events
│   ├─ Partitions: 32 (throughput)
│   └─ Retention: 24 hours
│
├─ Monitoring: Application Insights
│   ├─ Custom metrics: decision latency (p50, p95, p99)
│   ├─ Custom metrics: trust score distribution
│   ├─ Logs: all decisions (structured)
│   └─ Alerts: latency >100ms, errors >1%
│
└─ Security: Managed HSM
    └─ Policy signing key material (read for verification only)
```

### Receipt Service → Azure Resources

```
Receipt Service
│
├─ Hosting: Container Apps
│   ├─ 3+ replicas (HA critical for signing)
│   ├─ Auto-scaling (3-10 replicas)
│   ├─ Min CPU: 1, Min Memory: 2GB
│   └─ Health probe: GET /healthz + signature verification
│
├─ Signing Keys: Managed HSM
│   ├─ Key: receipt-signing-key
│   ├─ Algorithm: RSA-4096 or ECDSA
│   ├─ Rotated: Annually or on-demand
│   ├─ Custody: 2-of-3 quorum (split key material)
│   └─ Audit: Every access logged
│
├─ Hot Storage: Cosmos DB
│   ├─ Database: frontdesk-receipts
│   ├─ Container: receipts (partitioned by date)
│   ├─ TTL: 90 days (configurable)
│   └─ Throughput: 5K RU/s
│
├─ Cold Storage: Archive Storage
│   ├─ Tier: Archive (7+ years retention)
│   ├─ Compression: gzip + encryption
│   ├─ Partitioning: By month
│   └─ Lifecycle: Auto-archive after 90 days
│
├─ Events: Event Hubs
│   ├─ Topic: receipt.events
│   ├─ Partitions: 16
│   └─ Retention: 7 days
│
├─ Monitoring: Application Insights
│   ├─ Metric: Receipt generation latency (target: <50ms p99)
│   ├─ Metric: Signature verification success rate (target: 100%)
│   ├─ Alerts: Generation failures, slow signing
│   └─ Logs: All signing operations (audit trail)
│
└─ Security: Key Vault + Managed HSM
    ├─ Receipt verification public key (Key Vault)
    ├─ HSM signing key (Managed HSM, quorum)
    └─ TLS certificate for service identity
```

### Policy Engine Service → Azure Resources

```
Policy Engine Service
│
├─ Hosting: Container Apps
│   ├─ 2+ replicas
│   ├─ Auto-scaling (1-5 replicas)
│   ├─ Min CPU: 0.5, Min Memory: 1GB
│   └─ Health probe: GET /healthz
│
├─ Configuration: Key Vault
│   ├─ Policy encryption keys
│   ├─ Signing keys (for policy versions)
│   └─ Service credentials
│
├─ Policy Storage: Cosmos DB
│   ├─ Database: frontdesk-policies
│   ├─ Container: policies (partitioned by tenant_id)
│   ├─ Container: policy-versions (audit trail)
│   ├─ Container: exceptions (time-series)
│   └─ TTL: Indefinite (audit retention)
│
├─ Cache: Redis
│   ├─ Active policies by tenant (5min TTL)
│   ├─ Policy exception list (5min TTL)
│   └─ Approval workflow templates (1hr TTL)
│
├─ Events: Event Hubs
│   ├─ Topic: policy.events
│   ├─ Partitions: 8
│   └─ Retention: 30 days
│
├─ Versioning: Azure Blob Storage
│   ├─ Container: policy-versions
│   ├─ File naming: {tenant_id}/{policy_id}/{version}.json
│   ├─ Retention: Indefinite (audit)
│   └─ Access: Read-only for audit
│
├─ Monitoring: Application Insights
│   ├─ Metric: Policy evaluation latency
│   ├─ Metric: Policy exception approval SLA
│   └─ Logs: All policy changes (change audit log)
│
└─ Compliance: Azure Policy
    ├─ Policy rules must pass approval before promotion
    ├─ Cannot delete historical policy versions
    └─ All changes logged and signed
```

### Identity Intelligence Service → Azure Resources

```
Identity Intelligence Service
│
├─ Hosting: Container Apps
│   ├─ 1-2 replicas (can be stateless)
│   ├─ Min CPU: 0.5, Min Memory: 1GB
│   └─ Health probe: GET /healthz
│
├─ Data Source: Microsoft Graph
│   ├─ Entra ID user discovery (daily sync)
│   ├─ Group membership (daily sync)
│   ├─ Directory roles (daily sync)
│   └─ Sign-in logs (real-time via Event Hubs integration)
│
├─ Identity State: Cosmos DB
│   ├─ Database: frontdesk-identities
│   ├─ Container: humans (partitioned by tenant_id)
│   ├─ Container: machines (partitioned by tenant_id)
│   ├─ Container: identity-activity (time-series)
│   └─ TTL: 12 months (per retention policy)
│
├─ Risk Scoring: Cosmos DB
│   ├─ Container: identity-risk-scores
│   ├─ Partitioned by tenant_id, updated hourly
│   └─ TTL: 3 months (rolling window)
│
├─ Events: Event Hubs
│   ├─ Topic: identity.events
│   ├─ Partitions: 8
│   └─ Retention: 30 days
│
├─ Integration: Entra ID
│   ├─ Application: FrontDesk Service Principal
│   ├─ Permissions: Directory.Read.All, SignInActivity.Read.All
│   ├─ Authentication: Managed Identity
│   └─ Consent: Admin consent (required once)
│
├─ Monitoring: Application Insights
│   ├─ Metric: Sync latency (target: <5min)
│   ├─ Metric: Identity discovery accuracy
│   ├─ Alerts: Sync failures, data inconsistency
│   └─ Logs: All identity changes
│
└─ Security: Key Vault
    ├─ Microsoft Graph API credentials
    └─ Service identity certificate
```

### Cost Intelligence Service → Azure Resources

```
Cost Intelligence Service
│
├─ Hosting: Container Apps or Functions
│   ├─ Functions preferred (async, scheduled)
│   ├─ Trigger: Timer (daily cost fetch)
│   ├─ Min CPU: 0.5, Min Memory: 1GB
│   └─ Health probe: Last execution timestamp
│
├─ Data Source: Azure Cost Management API
│   ├─ Daily cost data fetch
│   ├─ Consumption by service, resource group, tag
│   ├─ Reserved Instance coverage
│   └─ Forecast API for future spend
│
├─ Cost Cache: Cosmos DB
│   ├─ Database: frontdesk-costs
│   ├─ Container: daily-costs (partitioned by date)
│   ├─ Container: cost-attribution (by identity, agent, mission)
│   └─ TTL: 3 years (for trending)
│
├─ Analysis: Azure Data Explorer (optional)
│   ├─ For advanced cost analysis and trending
│   ├─ KQL queries for cost anomalies
│   └─ Retention: 1 year (performance) + 7 years (archive)
│
├─ Events: Event Hubs
│   ├─ Topic: cost.events
│   ├─ Partitions: 4
│   └─ Retention: 30 days
│
├─ Recommendations: Cosmos DB
│   ├─ Container: cost-recommendations
│   ├─ Types: rightsize, idle, commitment
│   └─ Impact: estimated savings in USD
│
├─ Monitoring: Application Insights
│   ├─ Metric: Cost fetch latency
│   ├─ Metric: Cost anomaly detection rate
│   └─ Alerts: Unexpected cost spikes
│
└─ Security: Key Vault
    ├─ Azure Cost Management API credentials
    └─ Service identity certificate
```

### Cloud Governance Service → Azure Resources

```
Cloud Governance Service
│
├─ Hosting: Container Apps
│   ├─ 1-2 replicas
│   ├─ Min CPU: 0.5, Min Memory: 1GB
│   └─ Health probe: GET /healthz
│
├─ Resource Discovery: Azure Resource Manager API
│   ├─ Query all resources in subscription
│   ├─ Multi-cloud: AWS CloudFormation, GCP Resource Manager
│   └─ Frequency: Hourly discovery scan
│
├─ Resource Inventory: Cosmos DB
│   ├─ Database: frontdesk-cloud
│   ├─ Container: azure-resources (partitioned by subscription)
│   ├─ Container: aws-resources (partitioned by account)
│   ├─ Container: gcp-resources (partitioned by project)
│   └─ TTL: 30 days (rolling window)
│
├─ Policy Compliance: Azure Policy
│   ├─ Policies: NIST, CIS, SOC 2 compliance checks
│   ├─ Evaluation: Real-time on resource creation
│   ├─ Reporting: Weekly compliance reports
│   └─ Remediation: Auto-remediate (with approval)
│
├─ Landing Zone Validation: Bicep + Policy
│   ├─ Pre-deployment IaC scanning
│   ├─ Post-deployment compliance check
│   ├─ Report: Pass/fail with violations
│   └─ Webhook: Fail gate on non-compliance
│
├─ Events: Event Hubs
│   ├─ Topic: cloud-governance.events
│   ├─ Partitions: 8
│   └─ Retention: 30 days
│
├─ Monitoring: Application Insights
│   ├─ Metric: Discovery latency
│   ├─ Metric: Compliance violation rate
│   └─ Alerts: New orphaned resources, policy violations
│
└─ Security: Key Vault
    ├─ Azure Resource Manager API credentials
    ├─ AWS API keys (encrypted)
    └─ GCP service account key (encrypted)
```

### CI/CD Governance Service → Azure Resources

```
CI/CD Governance Service
│
├─ Hosting: Container Apps
│   ├─ 2+ replicas (high availability)
│   ├─ Min CPU: 0.5, Min Memory: 1GB
│   └─ Health probe: GET /healthz
│
├─ GitHub Integration: GitHub Apps
│   ├─ App: FrontDesk CI/CD Gate
│   ├─ Permissions: workflow, contents, statuses, checks
│   ├─ Webhooks: push, pull_request, workflow_run
│   └─ Token: GitHub App private key (in Key Vault)
│
├─ Azure DevOps Integration: Personal Access Token
│   ├─ Token scope: Build (execute)
│   ├─ Token: Stored in Key Vault
│   └─ Rotation: Quarterly
│
├─ Pipeline State: Cosmos DB
│   ├─ Database: frontdesk-cicd
│   ├─ Container: pipelines (partitioned by repo)
│   ├─ Container: deployments (audit trail)
│   └─ TTL: 12 months
│
├─ Approval Queue: Service Bus
│   ├─ Queue: deployment-approvals
│   ├─ TTL: 7 days
│   └─ Max delivery: 3 attempts
│
├─ IaC Validation: Azure Policy + GitHub Actions
│   ├─ Terraform validation (terraform plan)
│   ├─ Bicep validation (bicep build)
│   ├─ Policy check: Azure Policy compliance
│   └─ Report: Inline GitHub check
│
├─ Events: Event Hubs
│   ├─ Topic: cicd.events
│   ├─ Partitions: 16
│   └─ Retention: 30 days
│
├─ Monitoring: Application Insights
│   ├─ Metric: Pipeline authorization latency
│   ├─ Metric: Deployment approval SLA
│   ├─ Alerts: Failed validations, policy violations
│   └─ Logs: All CI/CD decisions (audit trail)
│
└─ Security: Key Vault
    ├─ GitHub App private key
    ├─ Azure DevOps PAT
    ├─ Policy encryption keys
    └─ Service identity certificate
```

---

## Network Architecture

### Multi-Tenant SaaS Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                    Internet (Public)                         │
└─────────────────────────────────────────────────────────────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
          ┌───▼────┐  ┌───▼────┐  ┌──▼────┐
          │ WAF    │  │ DDoS   │  │ Front  │
          │ Azure  │  │ Protect│  │ Door   │
          └────────┘  └────────┘  └──┬─────┘
                          │
              ┌───────────┴───────────┐
              │                       │
        ┌─────▼──────┐         ┌──────▼──┐
        │ East US    │         │ West EU │
        │ (Primary)  │         │ (DR)    │
        └─────┬──────┘         └──────┬──┘
              │                       │
      ┌───────┴────────────┬──────────┴───────┐
      │                    │                  │
  ┌───▼────────────────────▼──┐        ┌──────▼───────┐
  │ Hub VNet (Shared)          │        │ Spoke VNet   │
  │ ├─ API Management          │        │              │
  │ ├─ Private Link endpoints  │        │ ├─ Services  │
  │ ├─ Bastion (admin)         │        │ ├─ Database  │
  │ └─ Network peering         │        │ └─ Cache     │
  └────┬────────────────────────┘       └──────┬───────┘
       │                                       │
       └───────────────────┬───────────────────┘
                           │
            ┌──────────────┴──────────────┐
            │                             │
       ┌────▼──────┐          ┌──────────▼─┐
       │ Cosmos DB  │          │ PostgreSQL │
       │ (global    │          │ (regional) │
       │ replication│          │            │
       │)           │          │            │
       └────────────┘          └────────────┘

┌──────────────────────────────────┐
│ Optional: Private Link to Customer
│ ├─ Egress to on-prem systems
│ ├─ Customer AD integration
│ └─ Encrypted tunnel
└──────────────────────────────────┘
```

### Networking Rules

**Inbound (Public-facing):**
```
Azure Front Door:443 (TLS 1.3+)
├─ TLS 1.3 minimum
├─ Modern cipher suites only
├─ HSTS headers (6 months)
├─ WAF rules: OWASP Top 10
└─ DDoS Protection Standard

API Management:
├─ Rate limiting (per tenant, per API key)
├─ Request validation
├─ Response transformation
└─ CORS (restricted origins)
```

**Internal (Service-to-Service):**
```
mTLS 1.3:
├─ Service certificates (2-year rotation)
├─ CN = service-name.frontdesk.internal
├─ Mutual authentication required
└─ All traffic encrypted

Private Link:
├─ Cosmos DB (private endpoint)
├─ PostgreSQL (private endpoint)
├─ Redis (private endpoint)
├─ Storage (private endpoint)
└─ Key Vault (private endpoint)
```

**Egress (Outbound):**
```
Managed NAT Gateway (public egress):
├─ All outbound traffic from Container Apps
├─ Static IP for customer firewalls
├─ Rate limiting: 64K connections per gateway
└─ Redundant gateways in HA setup

Private Link (to customer systems):
├─ Encrypted tunnel to customer on-prem
├─ mTLS authentication
├─ No internet routing
└─ Isolated DNS resolution
```

---

## Security Architecture

### Authentication & Authorization

**External (Customer-facing):**
```
┌─ OAuth 2.0 (for API clients)
│  ├─ Authorization Code Flow
│  ├─ Client Credentials (for M2M)
│  └─ PKCE (for SPAs)
│
├─ Entra ID B2B (for user accounts)
│  ├─ Guest accounts for external users
│  ├─ MFA required (default: Authenticator)
│  └─ Conditional Access (IP, risk, device)
│
└─ Service Principal (for CI/CD, integrations)
   ├─ Certificate-based auth (no secrets in CI/CD)
   ├─ Role-based permissions (least privilege)
   └─ Audit logging (every authentication)
```

**Internal (Service-to-Service):**
```
Managed Identity:
├─ All Container Apps use Managed Identity
├─ Role assignments (RBAC) for resource access
└─ No secrets in code or environment

Service Mesh (optional):
├─ Istio or Linkerd for mTLS
├─ Service-to-service encryption mandatory
└─ Network policies (deny-all default)
```

### Data Encryption

**At Rest:**
```
Cosmos DB:
├─ Database-level encryption (always-on)
├─ Customer-managed keys (CMK) optional
├─ Azure-managed keys (default)
└─ TDE for PostgreSQL
   
Key Vault:
├─ Secrets encrypted with service key
├─ Compliance: FIPS 140-2 L2+
└─ Access: RBAC + IP restrictions

Storage:
├─ Blob Storage: SSE with Azure-managed keys
├─ Archive Storage: Compression + encryption
└─ Optional CMK for sensitive workloads
```

**In Transit:**
```
TLS 1.3 minimum (everywhere):
├─ All customer-facing APIs: TLS 1.3
├─ Service-to-service: mTLS 1.3
├─ Database connections: TLS encryption
├─ Cache connections: TLS encryption
└─ Event Hubs: TLS 1.2+ (SB protocol)

Certificate Management:
├─ Azure-managed certificates (public APIs)
├─ Customer-supplied certificates (optional)
├─ Auto-renewal 30 days before expiration
└─ Audit logging of certificate operations
```

### Key Management

**Managed HSM (FIPS 140-2 L3):**
```
Managed HSM:
├─ Receipt signing key (RSA-4096 or ECDSA)
├─ Key custody: 2-of-3 quorum (split escrow)
├─ Access: Only Runtime Authority & Receipt Service
├─ Rotation: Annual or on-demand
├─ Audit: Every operation logged and signed
└─ Backup: Geographic redundancy, encrypted

Key Rotation Policy:
├─ Automatic rotation: Every 365 days
├─ Manual rotation: On-demand with approval
├─ Versioning: All previous versions retained (audit)
└─ Zero-downtime rotation (old+new keys valid)
```

**Key Vault (FIPS 140-2 L2):**
```
Key Vault:
├─ Service configuration secrets (database passwords, etc.)
├─ API keys (for integrations)
├─ TLS certificates (service identity)
├─ Managed identity credentials (optional)
├─ Access: Restricted to specific services (RBAC)
├─ Auditing: All access logged
└─ Compliance: Immutable audit logs (cannot delete)
```

### Compliance & Audit

**Audit Logging:**
```
Azure Monitor Logs:
├─ All authorization decisions (immutable)
├─ All policy changes (immutable)
├─ All identity provisioning (immutable)
├─ All cost allocations (immutable)
├─ All receipt operations (immutable)
└─ Retention: 2 years (archive after)

Query via KQL:
├─ Decision audit trail by actor
├─ Policy change history
├─ Receipt verification results
├─ Service health and performance
└─ Security events and anomalies
```

**Compliance Readiness:**
```
Built-in Evidence:
├─ SOC 2 Type II: Availability, Security, Confidentiality
├─ ISO 27001: Information security management
├─ HIPAA: Healthcare data protection (BAA required)
├─ SOX: Financial system audit trails
├─ GDPR: Data residency, deletion, consent
├─ PCI-DSS: Credit card data (not stored)
├─ CMMC: Cybersecurity maturity
└─ FedRAMP: Federal government compliance (optional)

Evidence Export:
├─ Receipts: Signed proof of every action
├─ Audit trail: Decision and policy history
├─ Compliance report: Framework mapping
├─ Evidence retention: 7+ years
└─ Export format: PDF (with digital signature)
```

---

## High Availability & Disaster Recovery

### Availability Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              Active-Active Architecture                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Region 1 (East US)          Region 2 (West Europe)          │
│  ├─ Container Apps (3x)      ├─ Container Apps (3x)         │
│  ├─ Cosmos DB (Primary)      ├─ Cosmos DB (Replica)        │
│  └─ PostgreSQL (Primary)     └─ PostgreSQL (Standby)        │
│                                                               │
│  Traffic Distribution:                                        │
│  ├─ Primary: 60% → Region 1                                  │
│  ├─ Secondary: 40% → Region 2                                │
│  └─ Automatic failover on latency>200ms or errors>5%         │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

**SLA Targets:**
- **Availability:** 99.99% uptime (monthly)
- **RTO (Recovery Time Objective):** <15 minutes
- **RPO (Recovery Point Objective):** <5 minutes

### Data Replication

**Cosmos DB (Multi-region):**
```
Write Region (East US):
├─ All writes go to primary
├─ Automatic replication to secondaries
├─ Multi-region writes optional (per table)
└─ RPO: <1 second

Read Regions (West Europe + others):
├─ Read-only replicas
├─ Eventual consistency (default)
├─ Strong consistency optional (added latency)
└─ Failover: Automatic if write region fails
```

**PostgreSQL (Cross-region standby):**
```
Primary (East US):
├─ Writes accepted here
├─ Streaming replication to standby
├─ WAL archiving to Archive Storage
└─ Backup: Daily snapshots + continuous WAL

Standby (West Europe):
├─ Read-only replica
├─ Automatic failover if primary fails
├─ RTO: <10 seconds
└─ RPO: <5 seconds
```

**Backup Strategy:**
```
Short-term (30 days):
├─ Cosmos DB: Automatic backup every 4 hours
├─ PostgreSQL: Continuous WAL archiving + daily snapshots
├─ Archive Storage: Daily lifecycle-based migration
└─ Retention: 30 days, immediate recovery

Long-term (7+ years):
├─ Archive Storage: Year-round cold backup
├─ Encryption: AES-256, customer-managed keys (optional)
├─ Immutability: WORM (Write-Once-Read-Many)
├─ Recovery: Via Archive Storage restore (2-4 hours)
└─ Compliance: Meets regulatory retention requirements
```

### Disaster Recovery Runbook

```
Scenario: Region 1 Failure

Step 1 (Detection): <2min
├─ Health check fails (East US region)
├─ Auto-failover triggers (Front Door)
└─ Traffic routed to Region 2

Step 2 (Service Recovery): <5min
├─ Container Apps in Region 2 scale up
├─ Cosmos DB failover (write region switch)
├─ PostgreSQL failover (promote standby)
└─ Cache pre-warming from Cosmos DB

Step 3 (Validation): <5min
├─ Health checks passing
├─ Decision latency <100ms p99
├─ Receipt signing operational
└─ Alerts cleared

Step 4 (Region Recovery): 15+ min
├─ Investigate root cause
├─ Restore Region 1 infrastructure
├─ Sync data from Region 2
├─ Re-enable Region 1 as write target
└─ Test failback (optional)
```

---

## Cost Model & Estimation

### Base Infrastructure (Monthly, Multi-tenant SaaS)

| Component | SKU | Cost | Notes |
|---|---|---|---|
| Container Apps | Consumption | $1.50/vcpu/hr + memory | ~$500-1000/month |
| Cosmos DB | Autoscale | 10K-50K RU/s | ~$2000-5000/month |
| PostgreSQL | D4s v3 | Compute + storage | ~$500-800/month |
| Managed HSM | HSM A3 | $5000/month | Per HSM, 2+ for HA |
| Key Vault | Standard | $0.60/operation | ~$100-200/month |
| Redis | Premium P1 | 6GB, 6 partitions | ~$500-800/month |
| Archive Storage | Cool tier | $0.01/GB/month | ~$100-500/month |
| Event Hubs | Standard | 1 TU = 1 in + 2 out MB/s | ~$100-300/month |
| API Management | Developer | 1 unit | ~$0.50/hour (~$360/month) |
| Front Door | Standard | $0.60 request + data transfer | ~$100-500/month |
| Application Insights | Ingestion | $2.50/GB | ~$200-500/month |
| Log Analytics | Data ingestion | $2.50/GB | ~$500-1000/month |

**Total Base Cost:** ~$7,500-15,000/month

### Per-Tenant Incremental Cost

| Component | Sizing | Cost | Notes |
|---|---|---|---|
| Cosmos DB | 100 RU/s per tenant | $50/month | Varies with usage |
| PostgreSQL | Shared storage | Negligible | Amortized |
| Archive Storage | 1GB per tenant (data) | $0.01/month | Negligible |
| Event Hubs | 1 partition per 1K tenant | $5-10/month | Shared infrastructure |
| Monitoring | ~5MB logs per tenant | $12.50/month | Shared infrastructure |

**Total Per-Tenant Cost:** ~$60-80/month (1000+ tenant breakeven)

### Customer-Owned Azure (Bicep deployment)

| Component | Sizing | Monthly | Notes |
|---|---|---|---|
| Container Apps | 1 vCPU, 2GB RAM | $50-100 | Per service |
| Cosmos DB | 1000 RU/s autoscale | $150-300 | Per database |
| PostgreSQL | D2s v3 (production) | $100-200 | Compute only |
| Managed HSM | 1 HSM | $5000 | HSM cost (optional) |
| Key Vault | Standard | $1-2 | Operations only |
| Redis | Standard C0 | $15-30 | Small cache |
| Archive Storage | Cool/Archive tier | $1-5 | Data archival |
| Monitoring | Standard tier | $50-100 | Application Insights |

**Customer-Owned Total (minimal):** ~$400-800/month
**Customer-Owned Total (production):** ~$5,500-6,000/month (if using HSM)

---

## Deployment Workflow

### SaaS Deployment (BlockSiFr)

```
1. Infrastructure as Code (Bicep)
   ├─ Environment: staging, production
   ├─ Regions: US East (primary), West Europe (DR)
   └─ Git repo: bicep/ directory

2. CI/CD Pipeline (GitHub Actions)
   ├─ Bicep lint and validation
   ├─ What-if analysis (Azure Resource Manager)
   ├─ Approval gate (human review)
   └─ Deploy via `az deployment group create`

3. Service Deployment (Helm + Docker)
   ├─ Build images for each microservice
   ├─ Push to Azure Container Registry
   ├─ Update Container Apps with new image
   └─ Health check and smoke tests

4. Configuration Management (Key Vault)
   ├─ Tenant secrets provisioned
   ├─ Database connection strings updated
   ├─ Cache pre-warmed
   └─ Services notified of configuration change

5. Validation & Monitoring
   ├─ Smoke tests (authorization decisions)
   ├─ Performance tests (latency, throughput)
   ├─ Compliance check (policy enforcement)
   └─ Alert thresholds configured
```

### Customer-Owned Deployment (Bicep)

```
1. Pre-deployment Planning
   ├─ VNet and subnet planning
   ├─ Region selection (data residency)
   ├─ Sizing (RU/s, storage, replicas)
   └─ Security requirements (NSG, firewall)

2. Deployment (One-time)
   ├─ Create resource group
   ├─ Run: az deployment group create --template-file main.bicep
   ├─ Enter parameters (region, sizing, security)
   └─ Deployment completes (~15-30 minutes)

3. Post-deployment Configuration
   ├─ Create admin user and API keys
   ├─ Import identity source (Entra ID)
   ├─ Define authorization policies
   ├─ Configure connectors (Salesforce, etc.)
   └─ Run smoke tests

4. Ongoing Operations
   ├─ Customer owns resource management
   ├─ Optional: BlockSiFr managed service (monthly fee)
   ├─ Updates: Apply new Bicep templates
   └─ Support: Via Azure Support + BlockSiFr technical support
```

---

## Monitoring & Observability

### Key Metrics

**Service Metrics:**
```
Container Apps:
├─ CPU utilization (target: 60-70%)
├─ Memory utilization (target: 60-70%)
├─ Replica count (autoscaling triggers)
├─ Request latency (p50, p95, p99)
├─ Request success rate (target: >99.9%)
└─ Error rate (5xx, timeouts) (target: <0.1%)

Cosmos DB:
├─ Request units consumed (RU/s trend)
├─ Latency (read, write)
├─ Replication lag (should be <1s)
├─ Throughput utilization (% of max)
└─ Autoscale activity
```

**Business Metrics:**
```
Authorization Decisions:
├─ Decisions per minute (throughput)
├─ Decision distribution (Allow/Throttle/Step-Up/Deny/Escalate)
├─ Average trust score
├─ Policy exception rate
└─ Approval SLA attainment
```

### Alerting

**Critical Alerts:**
```
1. Authorization Service Degradation
   ├─ Latency >100ms p99 (page on-call)
   ├─ Error rate >1% (page on-call)
   └─ Unavailability >1min (page on-call)

2. Data Integrity Issues
   ├─ Receipt signing failures (page on-call)
   ├─ Replication lag >5min (alert, investigate)
   └─ Backup failures (alert, investigate)

3. Security Events
   ├─ Unauthorized API access (page security team)
   ├─ HSM key access anomalies (page on-call)
   └─ Certificate expiration <30 days (alert)

4. Capacity Issues
   ├─ Cosmos DB throttling (alert, scale up)
   ├─ Redis eviction (alert, scale up)
   └─ Container app crash loop (page on-call)
```

---

## Compliance & Regulatory

### Compliance Frameworks

| Framework | Status | Scope | Gap |
|---|---|---|---|
| SOC 2 Type II | Ready | Availability, Security, Confidentiality | Integrity |
| ISO 27001 | Ready | ISMS, access control, encryption | Information handling (supplier mgmt) |
| HIPAA | Configured | BAA required, data encryption, audit logs | HIPAA Business Associate Agreement |
| GDPR | Configured | Data residency, deletion, export, consent | DPIA may be required per use case |
| SOX | Ready | Financial audit trails, change control | Applicability depends on customer |
| PCI-DSS | Not Applicable | No credit card data storage | Consider if payment processing added |
| CMMC | Ready | Security controls for defense contractors | Certification required separately |
| FedRAMP | Not Ready | Requires separate gov cloud deployment | Azure Gov Cloud support needed |

### Data Residency Options

```
Multi-region (default):
├─ Data replicates between East US and West Europe
├─ Not compliant with EU data residency (GDPR)
└─ Good for global performance and DR

EU-only (GDPR):
├─ Primary region: West Europe (Amsterdam)
├─ Replica region: North Europe (Dublin)
├─ All customer data stays in EU
└─ No cross-Atlantic data transfer

US-only (FedRAMP):
├─ Primary region: US Gov Virginia
├─ Replica region: US Gov Texas
├─ Requires Azure Gov Cloud
└─ Separate compliance audits

Customer-selected:
├─ Customer specifies region and replication
└─ Available in customer-owned deployment model
```

---

## Optimization & Cost Control

### Cost Optimization Recommendations

1. **Reserved Capacity (Cosmos DB):** 30% savings with 1-year commitment
2. **Autoscaling Tuning:** Reduce max RU/s to match peak load
3. **Archive Storage:** Lifecycle policy to move old receipts to archive
4. **Cache Optimization:** TTL tuning to reduce cache misses
5. **Regional Affinity:** Route requests to nearest region
6. **Container App Sizing:** Right-size CPU/memory per service

### Performance Optimization

1. **Database Indexing:** Index common queries (tenant_id, created_at)
2. **Query Caching:** Redis for policy, identity state
3. **Batch Operations:** Group multiple requests when possible
4. **Async Processing:** Use Event Hubs for non-critical operations
5. **CDN Caching:** Cache static assets at Front Door
6. **Compression:** gzip for API responses

---

## Appendix: Technology Stack

| Layer | Technology | Version | Alternative |
|---|---|---|---|
| **Compute** | Azure Container Apps | Latest | AKS, Azure Functions, VMs |
| **Database (State)** | Azure Cosmos DB | Core (SQL API) | PostgreSQL, MongoDB Atlas |
| **Database (Audit)** | PostgreSQL | 14+ | SQL Server, Aurora |
| **Cache** | Azure Cache for Redis | Premium | Memcached, DynamoDB |
| **Messaging** | Azure Event Hubs | Standard | Kafka, RabbitMQ, Service Bus |
| **Key Management** | Azure Managed HSM | Latest | AWS CloudHSM, Vault |
| **Secrets** | Azure Key Vault | Standard | HashiCorp Vault, AWS Secrets Manager |
| **Storage** | Azure Blob Storage | Hot/Cool/Archive | S3, GCS |
| **API Gateway** | Azure API Management | Developer/Standard | Kong, AWS API Gateway |
| **Networking** | Azure Front Door | Standard | CloudFlare, Akamai |
| **Monitoring** | Application Insights | Latest | Datadog, New Relic |
| **Logging** | Azure Log Analytics | Latest | ELK, Splunk |
| **IaC** | Bicep | Latest | Terraform, ARM, Pulumi |

---

End of Azure Reference Architecture

This document provides the complete technical blueprint for FrontDesk deployment on Azure across all deployment models.
