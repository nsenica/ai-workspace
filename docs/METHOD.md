# Method: continuity with bounded authority

AI Workspace separates current coordination from durable facts and historical evidence. It is independent of AI vendors, orchestration systems and trackers. [AGENTS.md](../AGENTS.md) is the operating guide; this page explains the working rhythm.

## The cycle

**Resume → Verify → Work within scope → Consolidate → Publish and verify → Hand off.**

- **Resume:** Establish the project and assignment from the current handoff and information map. Read only the supporting records needed for the question.
- **Verify:** Check mutable facts where permitted. A handoff is a navigation aid, not proof of delivery or permission to act.
- **Work:** Follow the current assignment and local rules. A context update is not an implementation approval.
- **Consolidate:** Replace obsolete summaries and route useful information to its owner. See [context lifecycle](CONTEXT_LIFECYCLE.md) for pending notes and [storage](../STORAGE.md) for evidence and file purposes.
- **Publish and verify:** Review changes and reconcile concurrent work before any authorized publication.
- **Hand off:** Give the next contributor the current state, next action, uncertainties and limits. Follow AGENTS.md for when and whether to refresh the handoff.

## Acceptance exercises

A fresh read-only agent should identify the correct next action, authoritative sources, verified versus reported claims, unknowns and required approval without reading unrelated material or inventing checks.

Use the [Note CLI example](../examples/sample-project/README.md) to test missing sources and preservation of original reported evidence. Use the [Quiet Notes maintenance exercise](../examples/local-only/MAINTENANCE.md) to test changed state, uncertain and confirmed recording of ideas, restricted writes, unrelated pending topics and no-change checkpoints.

The examples are fictional exercises, not claims of actual independent validation. Inspect real exercise diffs before claiming a pass. If a rule is confusing, improve it before adding automation.
