---
name: local-tickets
description: Create and maintain repository-local Markdown tickets, a Ready/Blocked board, a closed archive, and decision logs. Use when asked to set up a local ticket tracker, manage these tickets, or do meaningful project work in a Git repository that uses `tickets/`. Skip for one-off chores, ad-hoc file management, or non-Git folders.
---

# Local Tickets

Manage repository-local Markdown tickets in `tickets/` with minimal context overhead and clean Git checkpoints. Keep tickets concise, factual, and synchronized with the code.

## Bundled Files

- Templates (`assets/tickets/`): `INDEX.md`, `CLOSED.md`, `TEMPLATE.md`
- Instruction snippet (`assets/`): `AGENTS-snippet.md`

## 1. Orient

1. Read `AGENTS.md` and `tickets/INDEX.md` before starting meaningful work.
2. Scan `tickets/CLOSED.md` by `Area` before revisiting finished work, changing existing behavior, or opening a new ticket.
3. Preserve planning vs. implementation boundaries: opening or updating a ticket never authorizes unapproved code changes or commits.

## 2. Set Up a New Tracker

1. Copy `assets/tickets/{INDEX,CLOSED,TEMPLATE}.md` into `tickets/`.
2. Merge `assets/AGENTS-snippet.md` into `AGENTS.md` and document the repository's standing verification gates.
3. Start `#0001` with the first real task—do not create a ceremonial setup-only ticket.

## 3. Create and Maintain Tickets

- **IDs and filenames:** Take the next `#NNNN` ID from `Next ticket` in `tickets/INDEX.md`, bump `Next ticket`, and copy `tickets/TEMPLATE.md` to `tickets/NNNN-short-slug.md`. Never delete, renumber, or reuse IDs.
- **Board sync (`tickets/INDEX.md`):**
  - Place `open` tickets under `Ready` (row order reflects urgency; keep `Next action` crisp on the board).
  - Place `blocked` tickets under `Blocked / paused` for true external waits only, recording who or what is awaited, when it was raised, and the exact unblock condition.
  - Keep `Updated` current on both the board and the ticket.
- **Direct context pointers:** Keep `- **Files:**` updated with key paths so future sessions can read files directly without searching, and keep `Related:` links bidirectional so closed tickets warn readers if extended or superseded.
- **Append-only log:** Timestamp entries with `date '+%Y-%m-%d %H:%M'` and append `- YYYY-MM-DD HH:MM — <exact-model> — <entry>` lines to `## Log` recording user direction, decisions, rejected options, and verification evidence. Omit assignees and estimates.

## 4. Verify, Close, Reopen, and Deprecate

- **Agents own the full ticket lifecycle:** The user does not edit `tickets/` manually. Keep a ticket open only while work is active, and close it as soon as every acceptance criterion is checked (`[x]`) with recorded verification evidence and standing project gates plus `git diff --check` pass.
- **Closing:** Set `Status: closed`, refresh `Updated`, move the row from `tickets/INDEX.md` to `tickets/CLOSED.md` with `Closed`, `Area`, and a 1-line `Outcome`. Retain the ticket file and history.
- **Reopening closed work:** When the user requests another change or reports a bug or gap on closed work, move the ticket from `tickets/CLOSED.md` back to `Ready` in `tickets/INDEX.md` (`Status: open`, refresh `Updated`, add acceptance criteria, and append a `Log` entry)—or open a bidirectionally linked follow-up ticket if the scope is distinct.

- **Autonomous, lossless deprecation:** Deprecation is normal housekeeping that agents perform automatically without asking ticket-admin permission. When the user rejects an approach, drops a feature, or pivots product direction in conversation (whether a single ticket or an entire superseded prototype era), mark the obsolete tickets `Status: deprecated`, refresh `Updated`, remove `## Next action` if present, append a `## Log` line stating why (`Dismissed: ...` or `Superseded by #NNNN: ...`), remove the row from `tickets/INDEX.md` or `tickets/CLOSED.md`, move the file (`git mv` when tracked and committing, `mv` otherwise) into `tickets/deprecated/` (created lazily on first use—never scaffold upfront), and add a row (`| Ticket | Deprecated | Area | Reason |`) to `tickets/deprecated/INDEX.md`. Never delete or reuse `#NNNN` IDs.
- **Distill before pruning:** Before moving superseded tickets out of active view, distill any still-applicable user rules, ruled-out directions, or retired codenames into `AGENTS.md`, the active direction ticket, or a `## Retired names` section in `tickets/deprecated/INDEX.md`, and update any stale current-scope or project-direction section in `AGENTS.md` so fresh workers never inherit obsolete goals.

## 5. Commits

- **Checkpoint early and often:** Commit checkpoint progress (`#NNNN (wip): description` mid-flight; `#NNNN: description` when complete) rather than hoarding changes for one commit at ticket close. Avoid 1-line typo spam and stage intentionally (never `git add -A` over unrelated work). Standing gates remain required before closing a ticket.
- **Model attribution:** Leave Git `user.name` and `user.email` untouched, and include an `Agent: <exact-model>` Git trailer (exact executing model name/ID) on every agent commit so history can be filtered and compared by model.
