# BlockSiFr Workspace Docs

BlockSiFr provides Runtime Authority for Continuous AI Execution. As AI systems move from single prompts to persistent multimodal work sessions, BlockSiFr verifies authority before meaningful actions execute and generates receipts proving what happened, why it was allowed, and under what trust state.

## Start Here

<table>
  <tr>
    <td><strong>Ecosystem</strong><br/><a href="./blockSifr-ecosystem.md">Runtime authority stack</a></td>
    <td><strong>Azure</strong><br/><a href="./azure/frontdesk-azure-reference-architecture.md">Azure reference architecture</a></td>
    <td><strong>Marketplace</strong><br/><a href="./marketplace/azure-marketplace-readiness.md">Marketplace readiness</a></td>
  </tr>
</table>

## Stack Statement

TTP expresses trust. SCIM-RE structures execution. RAP decides authority. Execution Exchange routes protected execution. CortexTrace records proof. FrontDesk operationalizes it.

## Repo Ownership

| Repo / Folder | Role | Boundary |
| --- | --- | --- |
| `ttp-protocol` | Trust, authority, decay, provenance, constraint, and proof semantics | Defines trust language, not product UX |
| `scim-re` | Runtime execution governance schemas and contracts | Structures requests, decisions, and receipts |
| `runtime-authority` | RAP decision engine | Decides authority before protected execution |
| `execution-exchange` | Protected execution routing | Normalizes and enforces actions before target systems |
| `cortextrace` | Evidence and receipt infrastructure | Records proof and evidence timelines |
| `frontdesk_v001` | AI Workforce Command Center | Operationalizes approvals, authority, impact, and evidence |
| `mpito` | Separate production readiness product workspace | Not part of FrontDesk runtime authority control plane |
| root planning files | Architecture, sitemap, ownership, language, routing | Source for cross-repo alignment |

## Protected Execution Rule

No protected action may execute in enforce mode unless it has passed runtime authority evaluation and produced or bound to an ExecutionReceipt.
