# CortexTrace Receipt Generation Flow

CortexTrace receipts are execution evidence for governed autonomous and AI-assisted engineering sessions.

## Flow

`start -> execute -> evaluate -> finalize -> receipt`

| Phase | Evidence Produced |
|---|---|
| start | session ID, actor, workspace baseline, git state, file hash snapshot, dependency/protected file hashes |
| execute | command chronology, command exit state, file writes, action event chain |
| evaluate | policy decision, runtime authority metadata, trust snapshot, risk score, provenance signals |
| finalize | session hash, action chain hash, baseline hash, final state hash, diff hash |
| receipt | durable JSON receipt, session record, latest-session pointer |

## Required Continuity Fields

- `sessionLineage`
- `trustSnapshot`
- `runtimeAuthorityMetadata`
- `policyEvaluationState`
- `receiptRelationships`
- `cryptographicContinuityReferences`

These fields preserve operational legitimacy, authority-before-execution, execution lineage, provenance continuity, and execution receipt relationships.
