# BlockSiFr

BlockSiFr builds the protected execution stack for AI-assisted engineering.

---

## Products

### CortexTrace — "Receipts for AI-assisted engineering."

Independent, developer-first. Works standalone without FrontDesk. Integrates with GitHub, Azure DevOps, Terraform, Bicep, CI/CD pipelines, and AI coding agents. CortexTrace proves engineering execution.

### Execution Exchange — "The trust-before-execution network."

Public runtime authority fabric. Metered APIs for agents, copilots, pipelines, and MCP tools. Execution Exchange authorizes runtime execution.

### FrontDesk — "Protect execution before it happens."

Enterprise command center for protected execution. Sits above Execution Exchange as the operator UX for grant management, approval workflows, receipt timelines, and trust signal visibility. FrontDesk protects enterprise execution.

---

## Adoption Ladder

```
GitHub / Azure DevOps / Terraform / Bicep / AI Coding Agent
        |
        v
   CortexTrace
   (prove engineering execution — works standalone)
        |
        v  optional
Execution Exchange
   (authorize runtime execution)
        |
        v  optional
    FrontDesk
   (protect enterprise execution)
```

Start with CortexTrace. Add Execution Exchange when you need metered runtime authorization. Add FrontDesk when you need enterprise policy, approval workflows, and a compliance command center.

---

## Runtime Stack

```
Agents / Copilots / APIs / MCP Tools / Pipelines
        |
        v
  Execution Exchange
        |
        v
  RAP (runtime-authority)
  + SCIM-RE
  + TTP
        |
        v
  CortexTrace receipt enrichment
        |
        v
  FrontDesk command center
```

RAP is the decision engine. SCIM-RE provides runtime identity and schema structure. TTP provides trust decay, trust transfer, and attestation proof semantics. CortexTrace records and enriches receipts. FrontDesk operationalizes governance.

---

## Repository Index

| Repo | Description |
| --- | --- |
| `cortextrace` | Developer-first receipt infrastructure. Records proof of engineering execution for GitHub, Azure DevOps, Terraform, Bicep, CI/CD, and AI coding agents. |
| `execution-exchange` | Public trust-before-execution network. Metered authorize/simulate/reauthorize API surface for agents, copilots, pipelines, and MCP tools. |
| `frontdesk_v001` | Enterprise protected execution command center. Grant management, step-up approval workflows, receipt timelines, and compliance evidence. |
| `runtime-authority` | RAP decision engine. Evaluates trust decay, grant validity, policy, and attestation. Called by Execution Exchange via `/re/authorize`. |
| `scim-re` | Runtime identity and authority protocol schema layer. Structures ExecutionRequests, AuthorityDecisions, and ExecutionReceipts. Not a commercial product. |
| `ttp-protocol` | Trust decay, trust transfer, and attestation proof semantics. Defines the trust language consumed by RAP and CortexTrace. Not a commercial product. |
| `docs` | Cross-repo architecture, demo guides, Azure reference architecture, and marketplace readiness. |

---

## Quick Start

### CortexTrace (standalone)

```bash
cd cortextrace
npm install
cp .env.example .env
npm run demo:compute
```

Generates a receipt with `status: verified_by_cortextrace`. No other service required.

### Execution Exchange

```bash
cd execution-exchange
npm install
cp .env.example .env
npm run dev
```

Simulate a decision without blocking:

```bash
curl -sS -X POST http://localhost:4000/exchange/simulate \
  -H 'content-type: application/json' \
  -d '{"identityId":"wid_ci_pipeline","action":"deploy","resource":"production"}'
```

### Runtime Authority (RAP)

```bash
cd runtime-authority
npm install
cp .env.example .env
npm run seed
npm run dev
```

Authorize an execution:

```bash
curl -sS -X POST http://localhost:3000/re/authorize \
  -H 'content-type: application/json' \
  -d '{"identityId":"wid_ci_pipeline","grantId":"grant_main_ci","action":"build","resource":"artifact"}'
```

### FrontDesk

See `frontdesk_v001` for setup. FrontDesk requires a running Execution Exchange and Runtime Authority instance. Set `RUNTIME_AUTHORITY_URL` and `EXECUTION_EXCHANGE_URL` in `.env` before starting.

---

## What is Protected Execution?

Protected execution means no meaningful action runs unless it has passed runtime authority evaluation and produced or been bound to an ExecutionReceipt.

The fail-closed rule: **in enforce mode, if authority, policy, or receipt binding is unavailable, execution is denied.** There is no permissive fallback.

Decisions returned by RAP:

| Decision | Meaning |
| --- | --- |
| `allow` | Execution permitted. Constraints satisfied. |
| `deny` | Execution blocked. Grant missing, expired, or policy failed. |
| `step_up` | Approval required before execution continues. |
| `throttle` | Execution permitted at reduced rate. Trust zone is degraded. |
| `escalate` | Requires human or higher-authority review. Trust zone is warning. |
| `constrain` | Execution permitted under explicit scope limits. |

Receipt states produced across the stack:

| State | Meaning |
| --- | --- |
| `recorded_by_cortextrace` | CortexTrace has recorded the event. |
| `verified_by_cortextrace` | CortexTrace has verified the event. |
| `policy_checked_by_cortextrace` | Policy evaluated by CortexTrace. |
| `exchange_authorized` | Execution Exchange has authorized the action. |
| `protected_by_frontdesk` | FrontDesk protection is active. |
| `blocked_by_frontdesk` | FrontDesk has blocked the action. |
| `unprotected` | No protection layer active. |
| `simulated` | Decision computed without enforcement. |

Trust zones:

| Zone | Score | Behavior |
| --- | --- | --- |
| `active` | 80–100 | Full execution permitted if constraints pass. |
| `degraded` | 60–79 | Throttle high-volume or sensitive actions. |
| `warning` | 35–59 | Step-up required before sensitive actions. |
| `critical` | < 35 | Fail-closed. Execution denied. |

---

## Product Ladder

**CortexTrace standalone**
Add CortexTrace to any GitHub workflow, Azure DevOps pipeline, Terraform run, or AI coding agent session. Receipts are generated immediately. No other BlockSiFr service required. Value: auditable proof of what executed, when, and from what context.

**CortexTrace + Execution Exchange**
Route execution through Execution Exchange for metered, policy-enforced authorization. Receipts are enriched with authority decisions. Suitable for multi-agent systems, MCP tools, and pipelines that need a trust gate before hitting production resources.

**FrontDesk enterprise**
Add FrontDesk as the operator command center. Manage grants, configure step-up approval workflows, view receipt timelines, export compliance evidence. Suitable for organizations with SOC 2, ISO 27001, or NIST compliance requirements.

---

## Protocol Primitives

SCIM-RE and TTP are protocol and schema layers, not commercial products. They are the substrate that CortexTrace, Execution Exchange, and RAP are built on. Implementers integrating directly with the wire format should read these specs. Application developers should use CortexTrace or Execution Exchange SDKs instead.

---

## Stack Statement

TTP expresses trust. SCIM-RE structures execution. RAP decides authority. Execution Exchange is the product surface. CortexTrace records proof. FrontDesk operationalizes it.
