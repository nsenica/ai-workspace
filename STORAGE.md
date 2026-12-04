# Storage and evidence conventions

Use the smallest set of files that helps an authorized contributor continue. These are conventions, not a file-type allowlist. [AGENTS.md](AGENTS.md) defines the operating rules.

## Document contracts

Create `projects/<slug>/HANDOFF.md`. Add other files as needed.

| Document | Contains | Avoid |
| --- | --- | --- |
| `WORKSPACE.md` | Project routing and standing local rules | Project status feed |
| `HANDOFF.md` | Last check, current state, sources, uncertainty, blockers, next actor/action and permission limits | Dated reports or competing current summaries |
| `INFORMATION.md` | Stable information owners, locations and permissions | Live task status |
| `PENDING.md` | Unfinished discussions or an index with next checks and destinations | Completed reports or duplicate durable records |
| `pending/<topic>.md` | One evolving unresolved topic | A full conversation transcript |
| `knowledge/<topic>.md` | Current findings, evidence pointers, limits and open questions | Interaction logs |
| `IDEAS.md` / `DECISIONS.md` | Local durable registers, only when designated | Mirroring external stores |
| `INDEX.md` | Navigation for supporting files | Another handoff |
| `evidence/<subject>/` | Reviews, reports, logs and reproducible checks | Overwriting original evidence |
| `designs/`, `artifacts/` | Useful deliverables, prototypes and outputs | Mandatory loading on every resume |
| `archive/` | Historical snapshots when genuinely needed | Routine copies of Git history |

Use [the lifecycle guide](docs/CONTEXT_LIFECYCLE.md) when moving pending information to a durable store. The handoff freshness rule lives in AGENTS.md.

### Soft review thresholds

These are starting suggestions for UTF-8 content, not measured optimum sizes, limits or reasons to delete information.

| Document | Typical target | Reconsider when above |
| --- | ---: | ---: |
| `WORKSPACE.md` | 3–8 KB | 15 KB |
| `HANDOFF.md` | 5–15 KB | 25 KB |
| `INFORMATION.md` | 3–10 KB | 15 KB |
| `PENDING.md` | 2–10 KB | 20 KB |
| Individual pending topic | As needed | 30 KB |
| Knowledge and evidence | As needed | Split or index by subject |

Small projects may need much less. Consolidate obsolete summaries, split by topic when useful, and preserve unique unresolved information and original evidence. Smaller files are not proof of completeness or freshness.

## Decisions and research

For decisions, retain date, status, decision maker, choice, reasons, alternatives, consequences and supersession in the designated store. A proposal is not an approval.

For substantial research, lead with current conclusions, evidence strength, open questions and next research step. Keep detailed evidence by subject or experiment. Historical reports are not current instructions. Use exact prior Git revisions rather than duplicate transcripts; retain a specific reconciliation item if unique unresolved details still need review.

## Evidence provenance

Keep originals, including important reported-only records. Later results or corrections belong in separate attributed records, not in rewritten evidence. Do not combine observations unless their run and revision relationship is known. Follow existing retention and access restrictions.

Record the relevant details:

- Identity: task/check, exact baseline and candidate revision or uncommitted fingerprint.
- Origin: date, producer, commands, tool versions and environment.
- Outcome: passes, failures, skips, warnings and unknowns.
- Verification: who checked what; reported or independently reproduced.
- Integrity: actual stored size and SHA-256 when useful. Redaction creates new bytes.
- Limits: missing originals, omitted checks, access or verification gaps.

The [example manifest](templates/evidence/manifest.example.json) is illustrative, not an enforced schema. Do not store a self-referential hash of the manifest itself.

## What to keep

Keep useful findings, bounded artifacts, reviewed logs, exact failures, fixtures and verified pointers. Routine transient outputs, caches, copied source trees and duplicate reports usually need not be retained. Raw evidence can be useful; file size alone is not a reason to delete it.

Keep large or restricted originals in approved access-controlled storage. Record a safe pointer, owner/retention expectation, size or hash if safe and verifiable, and access limitations. Do not expose private evidence through public artifact hosting. See [Security](docs/SECURITY.md).
