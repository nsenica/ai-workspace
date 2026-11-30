# Project name — information ownership

**Optional project-local routing.** Fill in only the categories you use. This file documents where project knowledge is **canonically recorded**; it does not grant permission to write there. Keep it a stable ownership and approval map, not a live task-status report. Use real, safe links or paths. If the project has no external system, AI Workspace can own the relevant categories.

| Category | Canonical destination | Notes / permission gate |
| --- | --- | --- |
| Ideas | &lt;issue tracker, or `IDEAS.md`&gt; | &lt;Who may register or triage?&gt; |
| Decisions | &lt;ADRs, tracker, or `DECISIONS.md`&gt; | &lt;Who approves decisions?&gt; |
| Tasks / acceptance | &lt;tracker, or project-selected local record&gt; | &lt;Who creates/changes statuses?&gt; |
| Research / knowledge | &lt;project docs or `knowledge/`&gt; | &lt;Authoritative versus exploratory?&gt; |
| Test/review evidence | &lt;controlled evidence store or `evidence/`&gt; | &lt;Provenance and access restrictions?&gt; |
| Live/runtime state | &lt;operational system or not applicable&gt; | &lt;Never infer from handoff&gt; |

**Always local to AI Workspace unless explicitly replaced:** `HANDOFF.md` (current coordination) and, when needed, `PENDING.md` or `pending/` (unmaterialized conversation context). Neither is a substitute for canonical records.

## Working rules

- Update this map when ownership, durable locations or authority boundaries change; current state belongs in `HANDOFF.md`.
- Only preserve valuable unresolved discussions in pending context.
- Before creating or editing a durable record, search the declared destination and respect its approval gates.
- On successful materialization, verify the authoritative record by read-back and remove redundant pending content.
- If materialization cannot be verified or is partial, preserve the unresolved context and disclose the gap.
- When ownership is unknown, do not assume that a local note is an approved task or decision.

See [context lifecycle](../../docs/CONTEXT_LIFECYCLE.md) for details.
