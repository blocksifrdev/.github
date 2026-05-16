# CortexTrace Session Recovery Logic

CortexTrace sessions behave as governed execution lineage containers. Recovery preserves evidence fidelity without inventing command lineage.

## Recovery Sources

| Source | Purpose |
|---|---|
| `.cortextrace/sessions/active.json` | Active session pointer, lifecycle state, baseline path, last lineage hash |
| `.cortextrace/sessions/sess_*.json` | Immutable baseline and execution context |
| `.cortextrace/sessions/actions-sess_*.json` | Ordered action event chain when available |
| Workspace snapshot | Current file state at stop or end |

## Recovery Rules

- If the active pointer is missing, no active session can be resumed.
- If the baseline is missing, finalization fails because provenance continuity cannot be proven.
- If the action log is missing, CortexTrace recovers lifecycle evidence and uses workspace-delta evidence with partial action-chain limitations.
- `stop` writes paused state and keeps the active pointer.
- `end` writes the final receipt before removing the active pointer.

## Orphan Cleanup

An orphaned active pointer is safe to finalize only when its baseline exists. A missing action log is not an orphan by itself; it becomes partial lineage evidence. Broken baseline references must be surfaced as errors because receipt generation would otherwise be incomplete.
