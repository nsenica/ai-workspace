# Storage and evidence conventions

These are flexible conventions, **not a fixed file-type allowlist**. Preserve what lets the next contributor discover, understand, reproduce, verify or reuse meaningful work. AI Workspace is maintained context, not an activity log.

## Document contracts

Create `projects/<slug>/HANDOFF.md`. Add other files only when useful. `WORKSPACE.md` is the optional workspace-wide project index and local rules.

| Document | Contains | Maintenance and exclusions |
| --- | --- | --- |
| `WORKSPACE.md` | Project routing, workspace-wide constraints | Update when routing or standing rules change; no project status feed or development history. |
| `HANDOFF.md` | One current snapshot, last check, sources, blockers, next action, authorization and uncertainty | Replace superseded state; do not stack reports. Refresh when a relevant supporting record changes the current gate. |
| `INFORMATION.md` | Stable category ownership, source locations and permission boundaries | Update when ownership or durable rules change; no live status or chronology. |
| `PENDING.md` | Short unresolved discussions or index with revisit triggers and destinations | No resolved reports or duplicated canonical records. |
| `pending/<topic>.md` | One evolving unresolved discussion | Update in place; retire resolved portions after verification or explicit discard. |
| `knowledge/<topic>.md` | Reusable findings, evidence references, limitations and open questions | Maintain current synthesis and topic evidence, not an interaction log. |
| `IDEAS.md` / `DECISIONS.md` | Durable local registers only for assigned categories | Do not mirror a canonical external system. Preserve decision provenance and supersession. |
| `INDEX.md` | Optional navigation when material grows | Link supporting documents, not a second handoff. |
| `evidence/<subject>/` | Reviews, logs, reports, comparisons, reproducible checks | Preserve original consequential evidence (including reported-only records), attribution and limits; retrieve selectively. |
| `designs/`, `artifacts/` | Diagrams, prototypes, useful bounded deliverables and generated outputs | Include provenance; not default resume input. |
| `archive/` | Deliberately preserved historical snapshots, if genuinely needed | Prefer exact Git references when sufficient; no routine duplicate archive. |

Names and directories are examples, not required infrastructure. A project using an external tracker, ADRs or other durable systems should refer to canonical records, not mirror them. If no suitable external store exists, AI Workspace may be canonical for explicitly assigned categories. See [lifecycle and materialization rules](docs/CONTEXT_LIFECYCLE.md).

### Soft review thresholds

The following are starting heuristics for UTF-8 content, not validated optimal sizes, mandatory limits or deletion quotas. A smaller file is not proof of freshness or completeness.

| Document | Typical target | Reconsider when above |
| --- | ---: | ---: |
| `WORKSPACE.md` | 3–8 KB | 15 KB |
| `HANDOFF.md` | 5–15 KB | 25 KB |
| `INFORMATION.md` | 3–10 KB | 15 KB |
| `PENDING.md` | 2–10 KB | 20 KB |
| Individual pending topic | As needed | 30 KB |
| Knowledge and evidence | As needed | Split or index by subject when useful |

Small projects may need much less. When a file grows, ask whether it still serves its purpose. Replace obsolete state, route verified records to their owners, consolidate or split topics, and retain unique unresolved information and original consequential evidence, including reported-only records, regardless of size.

## Keep active context useful and fresh

A handoff leads with current status, next actor/action, authoritative references, known uncertainty and no-go boundaries. Keep detailed provisional discussion in pending context and link it only when relevant. Replace the summary rather than append chronologies. A no-change checkpoint is valid.

At a meaningful authorized context checkpoint, if a supporting record changes a project's current state, blocker, gate, next actor/action or authorization boundary, refresh its `HANDOFF.md` in the same update only when that file is within the granted write scope. For cross-project work, check authorization for each affected project and handoff separately. If a handoff edit is outside scope, including a file-specific restriction, leave it unchanged, report that it is stale and propose the refresh to an authorized actor. Technical writability is not authorization. Research-only updates that do not affect the current state or next gate need no handoff edit.

Maintain substantial knowledge as a navigable current synthesis: conclusions, evidence strength, open questions and next research gate. Keep detailed evidence by subject or experiment; preserve dates, identity, attribution and limitations. Historical evidence must not masquerade as current instructions. Use exact prior Git revisions for interaction provenance rather than growing an active transcript. Reconcile or preserve unique outstanding details with precise retrieval pointers and an open reconciliation item; do not claim that relocation or a Git pointer proves canonical materialization.

For meaningful decisions, preserve decision, date, status, rationale, alternatives, implications and supersession in the designated store. Proposals are not approvals. After verified materialization, retire redundant pending context; keep unresolved portions. Retiring a note does not securely erase Git history.

## Evidence provenance

Preserve the original consequential record even when it is only a producer report or has not been independently verified. Store later observations and corrections separately with their own provenance; link them without merging outcomes from uncertain run or revision identities. Update the current synthesis, not the original evidence. Respect existing access and retention restrictions.

For consequential evidence, provide the relevant fields:

- Identity: task/check, exact baseline and candidate revision (or declared uncommitted fingerprint).
- Origin: when, by whom/what, commands, tool versions and environment.
- Outcome: passes, failures, skips, warning and uncertainty, not just a green/red label.
- Verification: producer-reported or independently reproduced? Who checked what?
- Integrity: size and SHA-256 of actual stored bytes where valuable; redacted content has a new identity.
- Limits: missing material, selective checks, unverifiable external assertions or access restrictions.

An optional illustrative machine-readable manifest is in [templates/evidence/manifest.example.json](templates/evidence/manifest.example.json). It is not enforced by a schema validator. Do not store a self-referential hash for the manifest itself.

## Data selection

Useful: unfinished discussions worth resuming, handoffs, plans, reproducible fixtures, exact failure-node lists, reviewed logs, comparisons, notes, mockups, research and verified references. Don't create a second active idea or decision record when a canonical one already exists.

Usually disposable: caches, routine transient outputs, complete copied source trees, duplicate reports and unreviewed giant dumps. Size alone is not a reason to delete original consequential evidence, including reported-only records, and raw formats are not prohibited merely because they are raw.

For large or restricted items, keep a durable access-controlled original elsewhere and record a safe pointer, owner/retention expectation, size/hash when verifiable, and access limitations. Do not publish private evidence to a public artifact service.

## Concurrent publication

Check latest remote state; stage narrowly, review diff, commit clearly and re-fetch to confirm publication. Use a branch or review gate for disputed, security-sensitive or consequential changes. Do not silently rewrite original evidence, whether reviewed or reported-only.

Follow [security guidance](docs/SECURITY.md) before sharing material.
