# Conversational context: capture, route, record, retire

A useful discussion may pause before anyone is ready to record an idea, decision or task. AI Workspace preserves that unfinished context without becoming a second backlog. Follow [AGENTS.md](../AGENTS.md) for operating rules and permissions.

## Choose the right home

| Record | Purpose |
| --- | --- |
| Pending context | An unfinished discussion worth resuming |
| Durable record | Information saved in the designated store for its category |
| Current handoff | Current state and next action, with relevant pointers |

Use the project's [information-ownership map](../templates/project/INFORMATION.md). A tracker may own tasks while a local `DECISIONS.md` owns decisions. If no store has been chosen, keep valuable pending context if permitted and ask where it belongs. Do not invent a task or approval. A destination does not grant permission to write there.

## Capture a discussion

Use `PENDING.md` or a topic file when a valuable conversation pauses, is handed over or risks being lost before durable recording. Summarize motivation, findings, alternatives, constraints, open questions, non-approvals, next check, destination and origin. Do not save routine acknowledgements or full transcripts.

A deferred idea already recorded in its designated store is not pending just because work is postponed. A discussion deferred before recording may still be pending. Age alone is not a reason to discard it.

## Record information and clear pending notes

```text
Unfinished discussion → Pending note → Continue or pause
                               │
                               ├─ Allowed write → Confirm saved record → Remove redundancy
                               │                       │
                               │                       └─ Uncertain or partial → Keep unresolved part
                               └─ Explicitly authorized discard → Remove active note
```

1. Find the designated store and search for an existing match. Check permission for the write or status change.
2. If authorized, save the information with its reasons and constraints; distinguish proposed ideas from accepted decisions.
3. Read back the saved record. Confirm its identity, content, status and publication as far as relevant and accessible. A report of a successful write or an unchecked draft is not enough.
4. Remove only the part of the pending note that is confirmed redundant. Keep unrelated topics and remaining questions. Link to the durable record if useful for the next action.

If a write fails, times out or cannot be confirmed, keep the unresolved note and disclose the gap. Search/read back before retrying to avoid duplicate records. If the owner explicitly authorizes discarding a discussion, remove the active note; preserve a reason in the decision store only if wanted and permitted. Removing active context does not securely delete Git history or other copies.

## Keep current context small

Use a short pending index when several topics exist. Evolve each topic in place. Keep only relevant pointers in the handoff; follow AGENTS.md for same-update freshness and out-of-scope handoffs. [Storage](../STORAGE.md) describes knowledge consolidation and evidence retention. A pinned historical revision is not proof that its unresolved content has been recorded or resolved.

## Cases to try

- External or local store: find and confirm the record before removing pending redundancy.
- Failed read-back: keep pending information and uncertainty.
- Already recorded: reconcile rather than duplicate.
- Partial recording: keep unique unresolved questions and other topics.
- Changed next action: refresh only an authorized handoff; otherwise report the stale snapshot.
- No new information: make no changes.

See the [fictional Note CLI example](../examples/sample-project/README.md), [Quiet Notes maintenance exercise](../examples/local-only/MAINTENANCE.md) and [Getting started](GETTING_STARTED.md).
