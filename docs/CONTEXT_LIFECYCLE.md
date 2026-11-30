# Conversational context: capture, route, materialize, retire

Conversations often produce useful information before anyone is ready to commit it to a project's durable system. AI Workspace bridges that gap. It must not become a competing backlog, collection of duplicate stale decisions, or activity log.

## Three kinds of records

1. **Working context (provisional):** An unfinished discussion, emerging idea, option, unresolved question or agreed postponement that would be costly to reconstruct. Preserve in `PENDING.md` or `pending/<topic>.md` until resolved.
2. **Durable project information:** An idea, decision, research finding or other record in the canonical location for that category. This may be an issue tracker, project documentation, database or AI Workspace itself.
3. **Current handoff:** A compact snapshot and pointer to relevant pending topics, verified state and next action. It is not a second copy of either record.

Ownership is configured per project and category, not fixed by this template. See [INFORMATION.md template](../templates/project/INFORMATION.md). Explicit local rules and real permissions override suggested defaults.

## Choose where information belongs

| Situation | Recommended handling |
| --- | --- |
| External designated store for ideas/decisions | Materialize there only with authorization. AI Workspace holds unfinished context plus useful pointers. |
| Tracker for tasks but not ideas | Route tasks to tracker; designate a store for ideas. |
| No suitable external store | AI Workspace may own particular categories, e.g. local `IDEAS.md` and `DECISIONS.md`. |
| Ownership unknown or conflicting | Preserve valuable pending context if permitted, identify ambiguity, do not invent a task, decision or approval. |
| Casual, redundant or already captured discussion | No new record. |

Authority is not permission. Designating a destination does not authorize an agent to create an idea, approve a decision, change task status, implement or publish anything.

## Capture at meaningful checkpoints

Capture useful provisional context when a discussion is paused, deferred, handed to another agent or at risk of loss before durable recording. Examples: feature exploration paused before registration; narrowed technical options needing evidence; a deferred decision whose rationale matters; a research observation without a suitable canonical home.

A standing workspace-write permission may cover routine safe capture. If read-only or lacking access, propose the note without claiming it was stored.

Capture a short synthesis, not a transcript: motivation, findings, alternatives/rejections, open questions, non-approvals, revisit trigger, intended destination and provenance. A tentative suggestion is not an accepted decision.

A conversation can continue without any commit. Update when meaningful state changes, at a natural pause, before substantial handoff or when materialization is verified. No timer, per-message write or automatic stale-item purge is required. Old age is not grounds for discarding a topic. Ask what the update replaces and what remains unresolved. No useful change means no commit.

## Lifecycle

```text
Conversation
    │ meaningful, not yet canonical
    ▼
Pending working context ────► Resume / revise / pause
    │
    ├──► Authorized materialization ─► Read back & verify ─► Retire pending
    │             │
    │             └── write failed / uncertain / partial ──► Keep pending
    │
    └──► Explicitly discarded ────────────────────────────► Retire pending
```

A recorded deferral in the canonical system is already materialized; don't keep an active pending copy merely because work is postponed. A conversation deferred before materialization belongs in pending context.

## Materialize safely

1. Find the destination. Read information ownership and relevant canonical records; search for an existing match before creating one.
2. Check authority. Determine whether the current task authorizes that write/status transition. If not, keep pending context and propose the action.
3. Write intentionally. Carry rationale and constraints, distinguish open questions from approved scope. Never invent acceptance or provenance.
4. Read back the authoritative record identity, contents, status and publication as far as accessible. An agent-reported success or unverified local draft alone is insufficient.
5. Retire only what has a verified home. Remove resolved material from active pending; keep the outstanding portion of partial materialization.
6. Keep a pointer only if useful. Link the canonical record from the handoff when the next step depends on it; avoid a parallel synopsis that can drift.

If a write times out or the response is lost, reconcile by searching/reading the destination before retrying. If read-back cannot be performed, mark materialization unverified and leave pending intact.

After an authorized explicit discard, retire provisional context; optionally record the reason as a durable decision only if the project wants to remember it. An already-canonical rejection should not become a duplicate local record. Retirement removes active context, not Git history, backups or copies. It is not secure deletion.

## Consolidate active context and maintain freshness

- Replace the handoff's previous current state rather than recording every transition. Preserve still-relevant uncertainty, rationale and links.
- At a meaningful authorized context checkpoint, if a supporting record changes a project's current state, blocker, gate, next actor/action or authorization boundary, refresh its `HANDOFF.md` in the same update only when that file is within the granted write scope. For cross-project work, check authorization for each affected project and handoff separately. If a handoff edit is outside scope, including a file-specific restriction, leave it unchanged, report that it is stale and propose the refresh to an authorized actor. Technical writability is not authorization. Research-only updates that do not affect the current state or next gate need no handoff edit.
- Use `PENDING.md` as a concise index when several topics exist. Update detailed topic files in place. A confirmed task completion belongs in its canonical task record, not another pending entry.
- Keep knowledge focused on current reusable findings and selectively retrievable topic evidence, not a chronological interaction log. Preserve dates, attribution, evidence limits and unique open questions. Preserve original evidence including reported-only records; attribute later observations separately. Historical evidence is not current instruction.
- If a historic note cannot be reconciled, retain its unresolved part or an explicitly open reconciliation item with topic pointers, exact prior revision and next check. A Git pointer does not prove canonical materialization. Review oversized active files against [document contracts](../STORAGE.md), not a deletion quota.

A handoff mentions a pending topic only when it affects the next step or avoids likely context loss. When context is materialized, update that pointer if necessary rather than copying the new record.

## Cases to test

- External tracker: an unregistered discussion survives a new session; no item is created without authorization. Verified matching canonical record permits retirement.
- Local canonical: a discussion moves to local `IDEAS.md` or `DECISIONS.md` after authorization and read-back; no duplicate pending text.
- Failure: external write appears successful but read-back unavailable; keep the note and uncertainty.
- Already exists: reconcile rather than create a duplicate.
- Discard: explicit owner disposition retires the discussion without inventing a task or approval.
- Freshness: supporting evidence changes the next gate; replace the handoff in the same update if authorized to edit it. If only a supporting file is authorized, leave the handoff unchanged and report the stale snapshot and proposed refresh. Do not grant new execution authority.
- No change: a routine confirmation or research-only detail that adds no durable value produces no commit.

See the [fictional external example](../examples/sample-project/README.md), [multi-checkpoint maintenance exercise](../examples/local-only/MAINTENANCE.md) and [getting started](GETTING_STARTED.md).
