# AI Workspace

**Keep AI-assisted project work understandable across conversations, agents and machines.**

A conversation ends, an agent loses context, or a different model takes over. AI Workspace gives the next contributor a small, Git-backed handoff: where the project stands, which systems are authoritative, what's unresolved, and what needs approval before anything changes.

It's a **method and collection of Markdown templates**, not an app to install. No server, database, framework, task tracker or particular AI model is required.

## Try it in five minutes

1. On GitHub, select **Use this template → Create a new repository**, and make your own workspace **private**. You can also copy the files into a private Git repository you control.
2. Create `projects/<slug>/` and copy [the handoff template](templates/project/HANDOFF.md) to `projects/<slug>/HANDOFF.md`. Fill in the current gate, authoritative sources, last-checked status and the next safe action.
3. Copy [the workspace index example](WORKSPACE.example.md) to `WORKSPACE.md`, replace the fictional project row and keep it private. The foundation ignores this local file by default; you can deliberately track it in your **private** repository.
4. Give a new agent **read-only access to the assigned project only** and ask:

   > Read `AGENTS.md`, `STORAGE.md`, `WORKSPACE.md` and `projects/<slug>/HANDOFF.md`. Identify the current gate, authoritative sources, verified versus reported claims, unresolved questions and the next action requiring approval. Do not modify files, start work or inspect other projects.

5. Compare its answer with the real source or task system. When a useful discussion is paused before formal recording, keep a concise, provisional note in `PENDING.md` and link it from the handoff only if relevant.

For exact setup steps and an exercise, see [Getting started](docs/GETTING_STARTED.md) and the [fictional handoff example](examples/sample-project/README.md).

## Resume a conversation

Copy this prompt into a fresh conversation, replacing the project and workspace placeholders. The workspace location may be an accessible repository URL or local path; specify a branch or revision when needed. Configure actual access separately. Omit optional files if the project does not use them.

> Let's continue our work on **[PROJECT]** using AI Workspace at **[WORKSPACE LOCATION]**.
>
> Read the workspace instructions, project index, current handoff and information-ownership map. Consult pending discussions and supporting knowledge only where relevant.
>
> Establish our current state, outstanding decisions, blockers and next steps. Verify relevant mutable facts against their authoritative sources where access permits; distinguish verified, reported and unknown information.
>
> Continue as my project coordination and discussion partner. Follow the workspace's authorization boundaries; resuming does not authorize implementation, task changes or deployment. Maintain context only within granted write scope.
>
> Keep the workspace accurate, concise and current. Consolidate existing information rather than accumulating reports. At meaningful checkpoints, refresh affected handoffs when state or next action changes, only within granted file-specific write scope; otherwise report the stale snapshot and propose a refresh. In all authorized updates, replace superseded state, preserve valuable unresolved discussions, and retire pending context only after verified materialization or explicit discard.
>
> Start by briefly summarizing where we left off and what you recommend we focus on next.

For a first read-only exercise, add **"Remain read-only; do not modify the workspace, initiate implementation, change tasks or deploy anything."** The detailed [agent instructions](AGENTS.md) and [storage contracts](STORAGE.md) still govern the work.

## A typical private workspace

```text
WORKSPACE.md                  # Private project index and local rules
projects/
  my-project/
    HANDOFF.md                 # Current state and next safe gate
    INFORMATION.md             # Optional: who owns decisions, tasks, evidence
    PENDING.md                 # Optional: valuable unresolved discussions
```

The public repository contains only generic guidance, [templates](templates/project/) and fictional [examples](examples/sample-project/README.md). **Real project directories and private handoffs belong in your private workspace, not in contributions to this upstream repository.**

## Where information belongs

| Information | Authority |
| --- | --- |
| Code and exact revisions | Source repository |
| Tasks, acceptance and statuses | Your designated task/issue system, if any |
| Approved decisions and other durable knowledge | The canonical store assigned to each category; sometimes AI Workspace itself |
| Actual operational state | Running service, database or other operational source |
| Current coordination | `HANDOFF.md`, with links rather than duplicate records |
| Valuable not-yet-recorded discussions | `PENDING.md` until verified materialization or explicit discard |
| Approvals, exceptions and permitted actions | Human operator or explicitly authorized controlling system |

The [information-ownership template](templates/project/INFORMATION.md) helps route categories without creating a second backlog. If a project has no external decision store, it **may** designate its own `IDEAS.md` and `DECISIONS.md` as canonical. A note in a handoff never grants permission to change an authoritative system.

## The working rhythm

**Resume → Verify → Work within scope → Consolidate → Publish and verify → Hand off.**

An agent should be able to answer: *What is known? What was merely reported? What has not been checked? What happens next? Who is allowed to do it?*

- Keep one active handoff concise and current: replace superseded state instead of appending. Git history holds previous versions.
- Refresh affected handoffs in the same meaningful checkpoint when supporting records change current state, blockers, gates, next actions or authorization boundaries, only if authorized to edit each handoff. Otherwise leave it unchanged, report the stale snapshot and propose the refresh. Research-only updates need no handoff edit when current state and gate are unchanged.
- Keep knowledge as current synthesis and topic evidence, not an interaction log. No useful change means no commit.
- Preserve meaningful unfinished discussions without treating them as approved tasks.
- Verify a new canonical record by reading it back **before** retiring the temporary pending note.
- Preserve original consequential evidence, even if reported-only; attribute later observations separately. Attribute tests, reviews and deployments to their evidence. A confident summary is not proof of delivery.
- Limit reads and writes to the explicitly assigned project. Git folders are conventions, **not access-control boundaries**.

See [Method](docs/METHOD.md), [Context lifecycle](docs/CONTEXT_LIFECYCLE.md) and [Security](docs/SECURITY.md).

## Maintain your workspace

AI Workspace is **maintained context, not an activity log**. Every update should consider what it replaces, not just what it adds.

| Document | Purpose | Maintenance |
| --- | --- | --- |
| `WORKSPACE.md` | Project routing and standing rules | No project status feed. |
| `HANDOFF.md` | One current snapshot and next gate | Replace superseded state; refresh when meaningful changes affect the gate, within granted file-specific write scope. |
| `INFORMATION.md` | Stable canonical ownership and permissions | Update when ownership or durable rules change. |
| `PENDING.md` | Unresolved discussions or short index | Retire verified-materialized or explicitly discarded entries; keep unresolved portions. |
| `pending/<topic>.md` | Detailed unresolved topic | Update in place. |
| `knowledge/<topic>.md` | Reusable research synthesis and evidence | Maintain conclusions, limitations and open questions; retrieve selectively. |
| `IDEAS.md` / `DECISIONS.md` | Canonical registers when designated | Do not mirror external records. |

Only create additional files when useful. See [document contracts and soft review thresholds](STORAGE.md); the targets are review prompts, not quotas. Try the [fictional multi-checkpoint maintenance exercise](examples/local-only/MAINTENANCE.md) to practice updating a gate and retiring a pending note without losing unique unresolved context.

## What is included?

- [`AGENTS.md`](AGENTS.md) — instructions for agents using a workspace within approved scope.
- [`STORAGE.md`](STORAGE.md) — evidence, provenance, retention and handoff conventions.
- [Project templates](templates/project/) — handoffs, optional routing, pending discussions and local idea/decision registers.
- [External-tracker example](examples/sample-project/README.md) — fictional two-agent review handoff.
- [Local-canonical example](examples/local-only/README.md) — fictional project whose ideas/decisions live in its workspace.
- [Getting started](docs/GETTING_STARTED.md), [Security](docs/SECURITY.md) and [Upstream synchronization](docs/UPSTREAM_SYNC.md).

## Scope, maturity and contributions

**v0.2 method — sustainable context and conversation continuity:** documentation-first and intentionally small. It has no automatic synchronization, agent orchestration, access isolation, approval enforcement or claim to verify external systems. Adopt the parts that serve your project, and confirm permissions in your actual tools.

Use the [contribution guide](CONTRIBUTING.md) to propose generic improvements. Never include real project names or identifiers, real handoffs, private repository references or history, internal paths, credentials or confidential evidence in a public contribution. Read the [release checklist](docs/RELEASE_CHECKLIST.md) before publishing a derivative workspace.

Licensed under the [MIT License](LICENSE).
