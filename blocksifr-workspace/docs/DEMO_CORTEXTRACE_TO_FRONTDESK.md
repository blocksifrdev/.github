# Demo: CortexTrace to FrontDesk

End-to-end walkthrough of the BlockSiFr adoption ladder — from a standalone CortexTrace receipt through Execution Exchange authorization to full FrontDesk protected execution.

Prerequisites: Node.js 20, npm, and access to the `cortextrace`, `execution-exchange`, `runtime-authority`, and `frontdesk_v001` repos in this workspace.

---

## Section 1: Standalone CortexTrace

**Goal:** Generate a GitHub PR receipt using CortexTrace with no other service running. Confirm the receipt is verified but not protected.

**Command:**

```bash
cd cortextrace
npm install
cp .env.example .env
npm run demo:compute
```

**Expected output fields:**

```json
{
  "receiptId": "ct_...",
  "surface": "github_pr",
  "repo": "blocksifr/cortextrace",
  "ref": "refs/pull/42/head",
  "actor": "ci-agent",
  "commitSha": "a1b2c3d4...",
  "status": "verified_by_cortextrace",
  "protectedByFrontDesk": false,
  "trustScore": null,
  "trustZone": null,
  "decision": null,
  "attestationRef": null,
  "issuedAt": "2026-05-14T10:00:00.000Z"
}
```

**Not protected message:**

```
[CortexTrace] Receipt issued: ct_...
[CortexTrace] Status: verified_by_cortextrace
[CortexTrace] FrontDesk protection: not active
[CortexTrace] To enable protected execution, configure EXECUTION_EXCHANGE_URL and rerun.
```

**Next step:** The receipt is stored locally. The engineering event is proven. Move to Section 2 to see a different surface, or jump to Section 3 to route through Execution Exchange.

---

## Section 2: Terraform Receipt

**Goal:** Show CortexTrace recording a Terraform plan/apply execution. Same receipt infrastructure, different surface.

**Command:**

```bash
cd cortextrace
npm run demo:compute -- --surface terraform --action plan
```

Or via environment variable:

```bash
CORTEXTRACE_SURFACE=terraform \
CORTEXTRACE_ACTION=plan \
CORTEXTRACE_RESOURCE=infra/production \
npm run demo:compute
```

**Expected receipt:**

```json
{
  "receiptId": "ct_...",
  "surface": "terraform",
  "action": "plan",
  "resource": "infra/production",
  "status": "verified_by_cortextrace",
  "protectedByFrontDesk": false,
  "issuedAt": "2026-05-14T10:01:00.000Z"
}
```

Key difference: `surface` is `terraform` instead of `github_pr`. Receipt structure, trust fields, and status behavior are identical across surfaces. CortexTrace is surface-agnostic.

**Next step:** Add Execution Exchange to evaluate a policy decision before this action proceeds.

---

## Section 3: Simulate via Execution Exchange

**Goal:** Send an authorization request to Execution Exchange in simulate mode. Receive a decision without any blocking side effect. Receipt status is `simulated`.

**Setup:**

```bash
# Terminal 1 — start Runtime Authority
cd runtime-authority
npm install && npm run seed && npm run dev
# Listening on http://localhost:3000

# Terminal 2 — start Execution Exchange
cd execution-exchange
npm install
cp .env.example .env
# Set in .env:
# RUNTIME_AUTHORITY_URL=http://localhost:3000
npm run dev
# Listening on http://localhost:4000
```

**Request:**

```bash
curl -sS -X POST http://localhost:4000/exchange/simulate \
  -H 'content-type: application/json' \
  -d '{
    "identityId": "wid_ci_pipeline",
    "grantId": "grant_main_ci",
    "action": "deploy",
    "resource": "production",
    "surface": "github_pr",
    "repo": "blocksifr/cortextrace",
    "branch": "main",
    "environment": "production"
  }'
```

**Expected response:**

```json
{
  "decision": "allow",
  "reason": "constraints_satisfied",
  "trustScore": 86.12,
  "trustZone": "active",
  "receiptId": "ct_sim_...",
  "status": "simulated",
  "enforced": false,
  "nextStep": "enable enforcement to protect this action"
}
```

`enforced: false` confirms simulate mode. The decision is computed and a receipt is issued, but no action is blocked or approved in production.

**Next step:** Switch from simulate to authorize to enable enforcement.

---

## Section 4: Enable FrontDesk Protection

**Goal:** Switch from simulate to enforce mode. POST to `/exchange/authorize`. Receive a binding decision that CortexTrace and FrontDesk treat as authoritative.

**Setup:**

Add to your `.env` in the Execution Exchange service:

```
RUNTIME_AUTHORITY_URL=http://localhost:3000
FRONTDESK_URL=http://localhost:5000
ENFORCE_MODE=true
```

Restart Execution Exchange.

**Request:**

```bash
curl -sS -X POST http://localhost:4000/exchange/authorize \
  -H 'content-type: application/json' \
  -d '{
    "identityId": "wid_ci_pipeline",
    "grantId": "grant_main_ci",
    "attestationId": "att_ci_valid",
    "action": "deploy",
    "resource": "production",
    "surface": "github_pr",
    "repo": "blocksifr/cortextrace",
    "branch": "main",
    "environment": "production",
    "bindingHash": "seed_ci_binding_hash",
    "paramsHash": "seed_ci_params_hash"
  }'
```

**Decision: allow**

```json
{
  "decision": "allow",
  "reason": "constraints_satisfied",
  "receiptId": "rcpt_...",
  "trustScore": 86.12,
  "trustZone": "active",
  "status": "exchange_authorized",
  "enforced": true,
  "nextStep": "execute"
}
```

**Decision: step_up**

```json
{
  "decision": "step_up",
  "reason": "attestation_stale",
  "receiptId": "rcpt_...",
  "trustScore": 42.3,
  "trustZone": "warning",
  "status": "exchange_authorized",
  "enforced": true,
  "nextStep": "approval_required"
}
```

**Decision: deny**

```json
{
  "decision": "deny",
  "reason": "grant_expired",
  "receiptId": "rcpt_...",
  "trustScore": 18.0,
  "trustZone": "critical",
  "status": "blocked_by_frontdesk",
  "enforced": true,
  "nextStep": "execution_blocked"
}
```

**Next step:** View the receipt in FrontDesk.

---

## Section 5: Protected Receipt in FrontDesk

**Goal:** Confirm FrontDesk shows the receipt with `protectedByFrontDesk: true` and all trust fields populated.

**Setup:** Start FrontDesk:

```bash
cd frontdesk_v001
npm install
cp .env.example .env
# Set in .env:
# EXECUTION_EXCHANGE_URL=http://localhost:4000
# RUNTIME_AUTHORITY_URL=http://localhost:3000
npm run dev
# UI at http://localhost:5000
```

**Navigate to:**

```
FrontDesk UI → Receipts → Receipt Detail → <receiptId from Section 4>
```

**Receipt detail fields:**

```json
{
  "receiptId": "rcpt_...",
  "status": "protected_by_frontdesk",
  "protectedByFrontDesk": true,
  "decision": "allow",
  "trustScore": 86.12,
  "trustZone": "active",
  "grantId": "grant_main_ci",
  "attestationRef": "att_ci_valid",
  "surface": "github_pr",
  "repo": "blocksifr/cortextrace",
  "actor": "ci-agent",
  "issuedAt": "2026-05-14T10:05:00.000Z",
  "chainHash": "sha256:...",
  "signature": "...",
  "signatureAlg": "HMAC-SHA256",
  "priorReceiptId": null,
  "priorReceiptHash": null
}
```

The receipt is chained and signed. `protectedByFrontDesk: true` confirms enforcement was active when the decision was made.

**Next step:** Trigger a step-up scenario to see the approval workflow.

---

## Section 6: Trigger Step-Up

**Goal:** Simulate stale attestation so RAP returns `step_up`. Approve in FrontDesk and reauthorize to receive a final `allow`.

**Step 1 — Use a stale attestation:**

Modify your authorize request to reference an expired attestation:

```bash
curl -sS -X POST http://localhost:4000/exchange/authorize \
  -H 'content-type: application/json' \
  -d '{
    "identityId": "wid_ci_pipeline",
    "grantId": "grant_main_ci",
    "attestationId": "att_expired",
    "action": "deploy",
    "resource": "production",
    "surface": "github_pr",
    "repo": "blocksifr/cortextrace",
    "branch": "main",
    "environment": "production",
    "bindingHash": "seed_ci_binding_hash",
    "paramsHash": "seed_ci_params_hash"
  }'
```

**Response:**

```json
{
  "decision": "step_up",
  "reason": "attestation_stale",
  "receiptId": "rcpt_stepup_...",
  "trustZone": "warning",
  "status": "exchange_authorized",
  "nextStep": "approval_required"
}
```

**Step 2 — Approve in FrontDesk:**

```
FrontDesk UI → Step-Up Queue → Pending → <receiptId> → Approve
```

FrontDesk records the approval and calls reauthorize on your behalf.

**Step 3 — Reauthorize (manual or via FrontDesk):**

```bash
curl -sS -X POST http://localhost:3000/re/reauthorize \
  -H 'content-type: application/json' \
  -d '{
    "priorReceiptId": "rcpt_stepup_...",
    "identityId": "wid_ci_pipeline",
    "grantId": "grant_main_ci",
    "action": "deploy",
    "resource": "production",
    "approval": {
      "approvedBy": "operator@blocksifr.com",
      "approvedAt": "2026-05-14T10:10:00.000Z",
      "justification": "Confirmed safe to deploy. Attestation reviewed manually."
    }
  }'
```

**Final response:**

```json
{
  "decision": "allow",
  "reason": "step_up_approved",
  "receiptId": "rcpt_final_...",
  "priorReceiptId": "rcpt_stepup_...",
  "trustZone": "active",
  "status": "protected_by_frontdesk",
  "nextStep": "execute"
}
```

The receipt chain now contains both the step-up receipt and the reauthorization receipt. The chain is intact and auditable.

**Next step:** Export the receipt trail for compliance evidence.

---

## Section 7: Compliance Evidence

**Goal:** Export the receipt trail and map it to compliance controls for SOC 2, ISO 27001, and NIST.

**Export receipt trail:**

```bash
# Via FrontDesk UI:
# Receipts → Filter by date range → Export → JSON or CSV

# Via API:
curl -sS "http://localhost:4000/exchange/receipts?from=2026-05-14T00:00:00Z&to=2026-05-14T23:59:59Z" \
  -H 'content-type: application/json'
```

**Trail structure:**

```json
{
  "receipts": [
    {
      "receiptId": "ct_...",
      "status": "verified_by_cortextrace",
      "surface": "github_pr",
      "issuedAt": "2026-05-14T10:00:00.000Z"
    },
    {
      "receiptId": "rcpt_stepup_...",
      "decision": "step_up",
      "status": "exchange_authorized",
      "issuedAt": "2026-05-14T10:08:00.000Z"
    },
    {
      "receiptId": "rcpt_final_...",
      "decision": "allow",
      "status": "protected_by_frontdesk",
      "priorReceiptId": "rcpt_stepup_...",
      "issuedAt": "2026-05-14T10:11:00.000Z"
    }
  ],
  "chainIntact": true
}
```

**Compliance mappings:**

| Control | Standard | How the receipt trail satisfies it |
| --- | --- | --- |
| Change management | SOC 2 CC8.1 | Every deployment action has a signed receipt with actor, timestamp, and decision. |
| Access control | SOC 2 CC6.1 | Grants are evaluated at runtime. Expired or missing grants produce `deny`. |
| Audit logging | SOC 2 CC7.2 | Receipt ledger is chained and tamper-evident via `chainHash`. |
| Privileged access | ISO 27001 A.9.2.3 | `step_up` decisions require explicit approval before sensitive actions proceed. |
| Incident evidence | ISO 27001 A.16.1.7 | Blocked actions emit `blocked_by_frontdesk` receipts with full context. |
| Least privilege | NIST SP 800-53 AC-6 | `constrain` decisions scope execution to declared parameters only. |
| Continuous monitoring | NIST SP 800-53 CA-7 | Trust scores decay continuously. Stale trust triggers `warning` zone enforcement. |

**FrontDesk compliance view:**

```
FrontDesk UI → Compliance → Receipt Trail → Select date range → Export PDF or JSON
```

The exported report includes: all receipts in the window, chain integrity verification, decision distribution (allow / deny / step_up / throttle / escalate / constrain), and actor activity summary.
