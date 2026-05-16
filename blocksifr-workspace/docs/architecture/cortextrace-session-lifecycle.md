# CortexTrace Session Lifecycle Architecture

CortexTrace is Execution Evidence Infrastructure for AI-Assisted Engineering.

Core statement: "Every AI-assisted merge becomes a verifiable execution receipt."

BlockSiFr provides trust infrastructure for autonomous execution by continuously verifying runtime legitimacy, routing operational trust across systems, and generating verifiable execution evidence before protected actions execute.

## Infrastructure Alignment

| Internet Infrastructure | Autonomous Infrastructure |
|---|---|
| TCP/IP routes packets | TTP routes trust |
| DNS resolves addresses | SCIM-RE resolves execution identity |
| TLS secures transport | RAP secures legitimacy |
| APIs expose capability | FrontDesk governs execution |
| SIEM observes activity | CortexTrace proves lineage |

## Session States

| State | Meaning | Persistent Artifact |
|---|---|---|
| started | A governed execution lineage container has a baseline snapshot, session metadata, and receipt staging. | `.cortextrace/sessions/active.json`, `.cortextrace/sessions/sess_*.json` |
| active | Commands and workspace mutations can be recorded into the active lineage. | `.cortextrace/sessions/actions-sess_*.json` |
| paused | `stop` preserves session continuity without generating a final receipt. | active pointer with `state: "paused"` and `lastLineageHash` |
| finalizing | `end` is closing lineage, policy state, trust snapshot, and receipt references. | transient active pointer state |
| completed | The session receipt, session record, and latest-session pointer are written. | `.cortextrace/receipts/receipt-sess_*.json`, `.cortextrace/sessions/session-sess_*.json` |

## Lifecycle Transitions

`start` creates session metadata, an active session pointer, workspace baseline, action event log, and initial lineage hash.

`record` appends command execution events, file modification metadata, exit status, action chain hashes, and command chronology.

`stop` pauses the governed execution lineage container. It writes a lifecycle event, preserves the baseline, updates active state to `paused`, records the latest lineage hash, and does not write a final receipt.

`end` finalizes the same session. It computes workspace delta, evaluates policy and risk, closes active state, writes a session record, writes an execution receipt, and updates `.cortextrace/latest-session.json`.

## Receipt Generation Flow

`start -> execute -> evaluate -> finalize -> receipt`

1. Start captures execution context: session ID, actor, cwd, git state, file hashes, dependency hashes, protected file hashes.
2. Execute records command chronology when commands are run through `record`, or preserves workspace-delta evidence when changes occurred outside command capture.
3. Evaluate computes trust/risk state, runtime authority metadata, policy evaluation state, secrets, CVE signals, and file impact.
4. Finalize writes lineage references: baseline hash, final state hash, action chain hash, session hash, diff hash, and receipt hash.
5. Receipt persists execution evidence, execution lineage, runtime legitimacy, provenance continuity, and receipt relationships to disk.

## Session Recovery Logic

If a session is interrupted, CortexTrace restores continuity from `.cortextrace/sessions/active.json` and the baseline snapshot. If the action event log is missing, `stop` and `end` recover a prompt lifecycle event and continue with workspace-delta evidence rather than fabricating command lineage.

Orphan handling rules:

- Missing active pointer means there is no resumable session.
- Missing baseline is fatal because lineage cannot be proven.
- Missing action log is recoverable as partial action-chain evidence.
- `stop` keeps active state for later `end`.
- `end` removes active state only after the receipt and session record are written.

## Receipt Guarantees

Every completed session receipt includes:

- receipt ID and session ID
- execution timestamps and lifecycle state
- trust snapshot and runtime authority metadata
- command execution history when captured
- file modification metadata
- policy evaluation state
- execution outcome
- receipt relationships
- cryptographic continuity references
- provenance continuity from baseline to final state
