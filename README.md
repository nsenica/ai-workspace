# AI Workspace

**Keep AI-assisted project work understandable across conversations, agents and machines.**

When a conversation ends, a small handoff in Git tells the next contributor where the project stands, what is known, what remains unresolved and what requires approval. Keep useful knowledge outside the chat without building another task tracker.

AI Workspace is a method and a collection of Markdown templates, not an app. No server, database, framework, task tracker or particular AI model is required.

## Try it in five minutes

1. On GitHub, choose **Use this template → Create a new repository**, and make your workspace **private**. Or copy the files into a private Git repository you control.
2. Create `projects/<slug>/` and copy the [handoff template](templates/project/HANDOFF.md) into it as `HANDOFF.md`. Fill in current state, sources, last check and next action.
3. Copy [WORKSPACE.example.md](WORKSPACE.example.md) to `WORKSPACE.md`, replacing the fictional project row. It is ignored by default; deliberately track it only in your private repository.
4. Give a fresh agent access to the assigned project only. Ask it to use the continuation prompt below with read-only scope.
5. Check its answer against the actual source and task systems. Save valuable unfinished discussions in `PENDING.md` when authorized.

See [Getting started](docs/GETTING_STARTED.md) for exact setup and a fictional exercise.

## Resume a conversation

Copy this prompt into a fresh conversation, replacing the project and workspace placeholders. Specify a branch or revision when needed. Configure actual access separately.

> Let's continue our work on **[PROJECT]** using AI Workspace at **[WORKSPACE LOCATION]**.
>
> Read AGENTS.md, the project index if present, and the project's current handoff and information-ownership map. Read supporting records only where relevant.
>
> Establish current state, outstanding decisions, blockers and next steps. Check relevant facts against their authoritative sources where access permits; distinguish verified, reported, unknown and blocked information.
>
> Continue as my project coordination and discussion partner. Follow the workspace rules and current permissions. Resuming does not authorize implementation, task changes or deployment.
>
> Keep context accurate, concise and current. Follow AGENTS.md when maintaining records.
>
> Start by briefly summarizing where we left off and what you recommend next.

For a first read-only exercise, add **"Remain read-only; do not modify the workspace, initiate implementation, change tasks or deploy anything."**

## Where information belongs

| Information | Home |
| --- | --- |
| Code and exact revisions | Source repository |
| Tasks, acceptance and status | Designated task system, if any |
| Ideas, decisions and research | Designated store for each category |
| Actual operational state | Running service or operational source |
| Current coordination | `HANDOFF.md` |
| Valuable unfinished discussions | `PENDING.md` until safely recorded elsewhere or explicitly discarded |
| Approvals and permissions | Human operator or authorized controlling system |

A project may designate AI Workspace as its own idea or decision store. The [information-ownership template](templates/project/INFORMATION.md) explains how to map categories without duplicating an existing backlog.

## Maintain your workspace

**AI Workspace is maintained context, not an activity log.** Replace outdated information; keep supporting evidence and unfinished discussions available without loading them all by default. Git preserves previous versions.

```text
WORKSPACE.md              # Private project index and local rules
projects/
  my-project/
    HANDOFF.md            # Current state and next action
    INFORMATION.md        # Optional: information owners and permissions
    PENDING.md            # Optional: unfinished discussions
```

Add other files only when useful. See [Storage](STORAGE.md) for file purposes and size guidance.

## Working rhythm

**Resume → Verify → Work within scope → Consolidate → Publish and verify → Hand off.**

Follow [AGENTS.md](AGENTS.md) for the operating rules. Try the fictional examples below in a disposable copy: a fresh read-only agent should identify the next action, sources, uncertainties and permission limits. Check actual exercise diffs before claiming a pass. Improve confusing instructions before adding automation.

## Explore the repository

- [AGENTS.md](AGENTS.md) — essential instructions for agents; other guides are read when needed.
- [Templates](templates/project/) — starting files for projects.
- [Note CLI](examples/sample-project/README.md) — fictional handoff with an unavailable external tracker.
- [Quiet Notes](examples/local-only/README.md) — fictional project with local ideas and decisions; includes a [maintenance exercise](examples/local-only/MAINTENANCE.md).
- [Context lifecycle](docs/CONTEXT_LIFECYCLE.md), [Security](docs/SECURITY.md) and [Upstream synchronization](docs/UPSTREAM_SYNC.md) — detailed references.

## Scope and contributions

The method is intentionally lightweight. It does not automate synchronization, run agents, enforce permissions, isolate projects or verify external systems. Actual access must be controlled by your tools.

The public repository contains generic guidance and fictional examples only. Keep real projects, private records, identifiers, history and evidence out of public contributions. See the [contribution guide](CONTRIBUTING.md) and [release checklist](docs/RELEASE_CHECKLIST.md).

Licensed under the [MIT License](LICENSE).
