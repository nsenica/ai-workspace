# Project name — current handoff

**Last checked:** YYYY-MM-DDTHH:MM:SSZ (or `not verified`)
**Stage/gate:** &lt;One sentence describing actual current stage, with source attribution&gt;
**Next actor/action:** &lt;Who should do exactly what next&gt;
**Authorization boundary:** &lt;Actions not approved; approvals needed&gt;

## Authoritative systems

| Domain | Authority | Last verified state |
| --- | --- | --- |
| Source | &lt;repository/ref&gt; | &lt;commit or unverified&gt; |
| Tasks (if configured) | &lt;designated task authority or not configured&gt; | &lt;status or unverified&gt; |
| Runtime (if relevant) | &lt;service/host&gt; | &lt;observed state or not checked&gt; |

This file is coordination context; authoritative systems win when they differ.

## What matters now

- **Confirmed:** &lt;Facts reproduced or checked, with evidence links&gt;
- **Reported, not independently verified:** &lt;Claims requiring verification&gt;
- **Unknown or blocked:** &lt;Information unavailable, incomplete or needing decision&gt;

## Next gate

1. &lt;Small, specific action and the actor permitted to perform it&gt;
2. &lt;What evidence makes the next transition safe?&gt;
3. &lt;Where to preserve the result?&gt;

## Durable pointers

- `INFORMATION.md` — optional; if present, defines where ideas, decisions and tasks belong.
- `PENDING.md` — optional; mention only when relevant to the next action.
- &lt;Links to relevant authoritative decisions, evidence, or research; omit placeholders when using this template.&gt;

## Do not

- &lt;Project-specific limits, e.g. no deployment or task state change without operator approval.&gt;
- &lt;Avoid copying another project's material.&gt;

**Maintenance:** Replace superseded state; do not stack dated reports or leave competing current summaries. When a supporting record changes the current state, blocker, gate, next actor/action or authorization boundary, refresh this handoff in the same checkpoint only when this file is within granted write scope. If it is outside scope, leave it unchanged, report the stale snapshot and propose a refresh. Capture valuable unfinished discussions in pending context, not here; retire redundant pending text only after verified materialization or explicit discard. Keep evidence in its designated storage. Review against the soft thresholds in `STORAGE.md`, not a deletion quota.
