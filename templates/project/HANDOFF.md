# Project name — current handoff

**Last checked:** YYYY-MM-DDTHH:MM:SSZ (or `not verified`)
**Stage/gate:** <One sentence describing actual current stage, with source attribution>
**Next actor/action:** <Who should do exactly what next>
**Authorization boundary:** <Actions not approved; approvals needed>

## Authoritative systems

| Domain | Authority | Last verified state |
| --- | --- | --- |
| Source | <repository/ref> | <commit or unverified> |
| Tasks (if configured) | <designated task authority or not configured> | <status or unverified> |
| Runtime (if relevant) | <service/host> | <observed state or not checked> |

This file is coordination context; authoritative systems win when they differ.

## What matters now

- **Confirmed:** <Facts reproduced or checked, with evidence links>
- **Reported, not independently verified:** <Claims requiring verification>
- **Unknown or blocked:** <Information unavailable, incomplete or needing decision>

## Next gate

1. <Small, specific action and the actor permitted to perform it>
2. <What evidence makes the next transition safe?>
3. <Where to preserve the result?>

## Durable pointers

- `INFORMATION.md` — optional; if present, defines where ideas, decisions and tasks belong.
- `PENDING.md` — optional; mention only when relevant to the next action.
- <Links to relevant authoritative decisions, evidence, or research; omit placeholders when using this template.>

## Do not

- <Project-specific limits, e.g. no deployment or task state change without operator approval.>
- <Avoid copying another project's material.>

**Maintenance:** Replace superseded state; do not stack dated reports or leave competing current summaries. When a supporting record changes the current state, blocker, gate, next actor/action or authorization boundary, refresh this handoff in the same authorized checkpoint. If writes are not authorized, report the stale snapshot and propose a change. Capture valuable unfinished discussions in pending context, not here; retire redundant pending text only after verified materialization or explicit discard. Keep evidence in its designated storage. Review against the soft thresholds in `STORAGE.md`, not a deletion quota.
