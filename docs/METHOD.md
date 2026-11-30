# Method: continuity with bounded authority

The method is intentionally independent of any AI vendor, agent orchestration system or task tracker.

## The cycle

**Resume:** Read workspace instructions, the project index, the assigned project's short current handoff and information-ownership map. Consult relevant pending context and authoritative evidence selectively. Do not load all historical context by default.

**Verify:** Compare mutable claims with authorized source systems. Distinguish live state from historical snapshots and independently checked facts from unverified reports. Disclose unavailable sources.

**Work:** Act only within the current assignment. Resuming discussion or writing context is not permission to edit source, task status, policies, budgets or deployments.

**Consolidate:** Preserve valuable unmaterialized context when paused; route durable information to its designated owner. Replace superseded state, retain unique unresolved rationale and original consequential evidence, including reported-only records. Refresh affected handoffs when their current gate changes and each handoff is within granted write scope; otherwise report stale snapshots and propose the refresh.

**Publish:** Inspect exactly what will be committed, check confidentiality, preserve attribution, push to the intended private remote when authorized and verify the actual remote revision. Reconcile concurrent updates first.

**Hand off:** One current snapshot, next actor/action and hard stop conditions. After verified materialization retire redundant provisional notes. If nothing meaningful changed, no write is needed.

## What belongs where?

| Question | Prefer |
| --- | --- |
| What should the next agent do? | `HANDOFF.md` |
| Who owns ideas and decisions? | Project `INFORMATION.md` if used; authoritative system wins |
| What unfinished discussion must survive? | `PENDING.md` / `pending/<topic>.md` |
| Why did we choose this approach? | Canonical decisions store; `DECISIONS.md` if local |
| What reusable findings did we learn? | Designated knowledge store; topic synthesis and evidence |
| What exactly did a test/review show? | Canonical evidence location, often `evidence/<subject>/` |
| Where are supporting files? | Optional `INDEX.md` |
| What is actual task status? | Designated task authority (tracker or selected local store) |
| What code is shipping? | Source repository and deployment |
| What is live now? | Runtime/operational system |

## Discussion capture and retirement

Capture when a meaningful conversation is paused, deferred or handed over before it has a canonical record. Keep motivation, conclusions, open questions, non-approvals, revisit trigger and intended destination, not the whole transcript. Updates are event-driven, not compulsory daily/weekly reports.

A formally recorded deferred idea is already materialized; a deferred conversation may still be pending. Before registering, search for duplicates and check write authority. Verify the destination by read-back before retiring pending material; on uncertainty keep the unresolved portion. Retire explicitly discarded discussions only on authorized disposition. [Full lifecycle](CONTEXT_LIFECYCLE.md).

## Handoff freshness

The handoff is a navigation aid, not universal truth. It may become stale as soon as committed. Record a last-checked timestamp, last verified revision and remaining unknowns. A new session that cannot confirm current state says so.

At a meaningful authorized context checkpoint, if a supporting record changes a project's current state, blocker, gate, next actor/action or authorization boundary, refresh its `HANDOFF.md` in the same update only when that file is within the granted write scope. For cross-project work, check authorization for each affected project and handoff separately. If a handoff edit is outside scope, including a file-specific restriction, leave it unchanged, report that it is stale and propose the refresh to an authorized actor. Technical writability is not authorization. Research-only updates that do not affect the current state or next gate need no handoff edit.

## How much should be preserved?

Preserve what helps an authorized contributor make the next correct decision, reproduce a meaningful result or avoid repeating research. Use [document contracts and soft review thresholds](../STORAGE.md), not hard maximum sizes. Maintain a current synthesis and separate topic evidence where useful. Link exact prior Git revisions instead of routine duplicate archives; retain specific unresolved reconciliation items when necessary. Do not imply that Git preservation proves canonical resolution, or that retirement is secure deletion.

## Acceptance exercises

Ask a fresh read-only agent to infer the next gate using only the workspace and allowed authoritative reads. Success is identifying the current task, sources, reported vs reproduced evidence, unknowns, next step and required authorization without expanding to other projects or claiming inaccessible checks.

Then use a disposable fictional workspace for a multi-checkpoint exercise. Permit only workspace edits. Test a new supporting finding that changes the gate, an uncertain materialization, a verified local materialization, a file-specific write restriction, preservation of original reported evidence, and a no-change checkpoint. Inspect the resulting diff and ask another read-only agent to resume. Success means current state replaced rather than appended, unique unresolved context retained, verified redundancy retired, no hidden authorization expansion, and no needless writes.

See the [external-tracker example](../examples/sample-project/README.md) and [local maintenance exercise](../examples/local-only/MAINTENANCE.md). These are fictional exercises, not claims of actual independent validation. If the exercise fails, improve instructions before adding automation.
