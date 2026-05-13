# Repository Naming Governance

## Naming Convention Rules
- **FrontDesk**: `frontdesk-{component}` (e.g., `frontdesk-ui`, `frontdesk-api`)
- **CortexTrace**: `cortextrace-{module}` (e.g., `cortextrace-runtime`, `cortextrace-sdk`)
- **MPITO**: `mpito-{functionality}` (e.g., `mpito-hardening`, `mpito-readiness`)
- **SCIM/Identity Tooling**: `scim-{tool}` (e.g., `scim-re`, `scim-gateway`)
- **Governance Engines**: `governance-{engine}` (e.g., `governance-policy`, `governance-runtime`)
- **AI Execution Tooling**: `ai-execution-{tool}` (e.g., `ai-execution-trust`, `ai-execution-observability`)
- **CLI Tools**: `cli-{tool}` (e.g., `cli-deploy`, `cli-governance`)
- **Detection Engines**: `detection-{engine}` (e.g., `detection-anomaly`, `detection-runtime`)
- **UI Systems**: `ui-{system}` (e.g., `ui-dashboard`, `ui-admin`)
- **SDKs**: `sdk-{language}` (e.g., `sdk-python`, `sdk-js`)
- **APIs**: `api-{service}` (e.g., `api-gateway`, `api-runtime`)
- **Infrastructure Repos**: `infra-{purpose}` (e.g., `infra-deployment`, `infra-monitoring`)
- **Demo Repos**: `demo-{use-case}` (e.g., `demo-smoke-test`, `demo-integration`)
- **Research Repos**: `research-{topic}` (e.g., `research-governance`, `research-ai`)

## Repo Tiering Model
- **Tier 1 (Core)**: FrontDesk, CortexTrace, MPITO, SCIM-RE.
- **Tier 2 (Supporting)**: SDKs, APIs, governance engines, detection engines.
- **Tier 3 (Experimental)**: Research repos, demo repos, CLI tools.

## Public vs Private Repo Strategy
- **Public**: Core platform repos, SDKs, APIs, and governance engines.
- **Private**: Experimental repos, internal tools, and infrastructure.

## Experimental Repo Labeling
- Prefix experimental repos with `exp-` (e.g., `exp-runtime-trust`).

## Archived Repo Policy
- Prefix archived repos with `archived-` (e.g., `archived-old-ui`).

## Security Disclosure Structure
- Use a dedicated `SECURITY.md` in each repo.
- Centralize security disclosures in the organization profile README.