## Work tracking

Read [tickets/INDEX.md](tickets/INDEX.md) before starting meaningful work and scan
[tickets/CLOSED.md](tickets/CLOSED.md) by `Area` before revisiting finished work. Follow
the `local-tickets` skill. **Agents own the full ticket lifecycle** (the user does not
edit `tickets/` manually): open or update the relevant ticket before coding, keep it open
only while active, close it once standing gates and `git diff --check` pass, and reopen
from `CLOSED.md` (or open a linked follow-up) when follow-up changes or bugs arise, and autonomously deprecate rejected tickets or superseded eras into `tickets/deprecated/` (distilling durable lessons forward) on clear product pivots.
Preserve planning vs. implementation boundaries. **Commit policy:** `<authorized on working branch | ask before committing>`—when committing, commit early as `#NNNN (wip): ...` checkpoints (`#NNNN: ...` when complete), leave Git author and committer settings untouched, and include an `Agent: <exact-model>` Git trailer.
