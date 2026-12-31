## Work tracking

Read [tickets/INDEX.md](tickets/INDEX.md) before starting meaningful work and scan
[tickets/CLOSED.md](tickets/CLOSED.md) before revisiting finished work. Follow the
`local-tickets` skill. **Agents own the
full ticket lifecycle silently under the hood** (the user does not monitor or edit `tickets/`):
open or update the relevant ticket before coding, keep `Ready` strictly agent-actionable
(park unresolved human decisions in `Blocked / paused`, never under `Ready`), close tickets
once agent-scoped work, standing gates, and `git diff --check` pass (human deploys or
out-of-scope manual checks do not block closing—note them in the log and reopen if issues
arise), reopen from `CLOSED.md` (or open a linked follow-up) on follow-up bugs/changes, and
autonomously deprecate rejected tickets or superseded eras into `tickets/deprecated/`
(distilling durable lessons forward) on clear product pivots. In orchestrator/multi-agent
runs, only the coordinator edits `INDEX.md`, `CLOSED.md`, `deprecated/`, and `Next ticket`;
workers stick to their assigned ticket. Preserve planning vs. implementation boundaries.
**Commit policy:** authorized on working branch (never push without explicit user
instruction)—commit early and often as `#NNNN (wip): ...` checkpoints (`#NNNN: ...` when
complete), leave Git author and committer settings untouched, and include an
`Agent: <exact-model-id>` Git trailer.
