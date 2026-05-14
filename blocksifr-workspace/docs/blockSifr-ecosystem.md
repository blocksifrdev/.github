# BlockSiFr Ecosystem

## Core Vision

BlockSiFr is Runtime Authority for Continuous AI Execution.

Static authentication is insufficient. Identity is not authority. Trust changes during execution. Every protected action must be evaluated at runtime, constrained or approved when needed, and recorded with an ExecutionReceipt.

## Stack

TTP expresses trust. SCIM-RE structures execution. RAP decides authority. Execution Exchange routes protected execution. CortexTrace records proof. FrontDesk operationalizes it.

```mermaid
flowchart TD
    TTP["ttp-protocol<br/>Trust + Authority Semantics"]
    SCIM["scim-re<br/>Execution Governance Schemas"]
    RAP["runtime-authority<br/>RAP Decision Engine"]
    EX["execution-exchange<br/>Protected Execution Routing"]
    CT["cortextrace<br/>Receipts + Evidence"]
    FD["frontdesk_v001<br/>AI Workforce Command Center"]
    SYS["Target Systems<br/>Zoho · Microsoft · GitHub · Azure · APIs · Cloud"]
    DOCS["docs<br/>Architecture + Operating Model"]

    TTP --> SCIM
    SCIM --> RAP
    RAP --> EX
    EX --> SYS
    SYS --> EX
    RAP --> CT
    EX --> CT
    CT --> FD
    FD --> RAP
    FD --> EX
    DOCS --> TTP
    DOCS --> SCIM
    DOCS --> RAP
    DOCS --> EX
    DOCS --> CT
    DOCS --> FD
```

## Execution Lifecycle

Observe -> Infer -> Plan -> Draft -> Propose -> Request Authority -> Execute -> Receipt -> Measure Impact

```mermaid
sequenceDiagram
    participant Agent
    participant EX as Execution Exchange
    participant RAP
    participant FD as FrontDesk
    participant System
    participant CT as CortexTrace

    Agent->>EX: Proposed protected action
    EX->>EX: Normalize to SCIM-RE ExecutionRequest
    EX->>RAP: /re/authorize
    RAP->>RAP: Evaluate trust, grant, policy, context
    RAP-->>EX: AuthorityDecision

    alt ALLOW / CONSTRAIN
        EX->>System: Execute authorized action
        EX->>CT: Bind ExecutionReceipt
        CT->>FD: Publish evidence timeline
    else STEP_UP
        EX->>FD: Create approval task
        FD->>CT: Commit pending receipt
    else DENY
        EX->>CT: Commit denied receipt
        EX-->>Agent: Block execution
    end
```

## MPITO Boundary

MPITO is a separate product workspace for vibe-coded app readiness, modernization assessment, production hardening, launch readiness, customer readiness, and funding readiness. It should remain distinct from FrontDesk and the runtime authority control plane.
