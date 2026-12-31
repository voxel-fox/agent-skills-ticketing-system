---
name: local-tickets
description: Create and maintain repository-local Markdown tickets, a Ready/Blocked board, a closed archive, and decision logs. Use when asked to set up a local ticket tracker, manage these tickets, or do meaningful project work in a Git repository that uses `tickets/`. Skip for one-off chores, ad-hoc file management, or non-Git folders.
---

# Local Tickets

Manage repository-local Markdown tickets in `tickets/` with minimal context overhead and clean Git checkpoints. `tickets/` is an under-the-hood engine for agents—the user does not monitor or edit the board. Keep tickets concise, factual, synchronized with the code, and quiet in conversation.

## Bundled Files

- Templates (`assets/tickets/`): `INDEX.md`, `CLOSED.md`, `TEMPLATE.md`
- Instruction snippet (`assets/`): `AGENTS-snippet.md`

## 1. Orient

1. Read `AGENTS.md` (or `CLAUDE.md`) and `tickets/INDEX.md` before starting meaningful work.
2. Scan `tickets/CLOSED.md` before revisiting finished work, changing existing behavior, or opening a new ticket (once `CLOSED.md` exceeds ~150 closed rows, read the top ~30 rows or search by keyword instead of loading the entire file).
3. Preserve planning vs. implementation boundaries: opening or updating a ticket never authorizes unapproved code changes or pushes.
4. Keep ticket administration silent: do not narrate routine ticket opening, closing, or deprecating, and do not ask the user for ticket-admin check-ins. Reserve chat interruptions for genuine product direction, taste calls, or decisions.

## 2. Set Up a New Tracker

1. Copy `assets/tickets/{INDEX,CLOSED,TEMPLATE}.md` into `tickets/`.
2. Merge `assets/AGENTS-snippet.md` into `AGENTS.md` and document the repository's standing verification gates.
3. Start `#0001` with the first real task—do not create a ceremonial setup-only ticket (for an already-underway repo, see §6).

## 3. Create and Maintain Tickets

- **IDs and filenames:** Take the next `#NNNN` ID from `Next ticket` in `tickets/INDEX.md`, bump `Next ticket`, and copy `tickets/TEMPLATE.md` to `tickets/NNNN-short-slug.md`. Never delete, renumber, or reuse IDs.
- **Orchestrator / multi-agent ownership (single-writer rule):** When an orchestrator or lead coordinates backend workers or parallel subagents, **only the orchestrator** edits `tickets/INDEX.md`, `tickets/CLOSED.md`, `tickets/deprecated/INDEX.md`, and mints `#NNNN` IDs (`Next ticket`). Workers treat their assigned `tickets/NNNN-*.md` (plus `Files:` and relevant `CLOSED.md` rows) as their brief, execute and verify, and either return results to the orchestrator or append only to their own ticket file. Keep `tickets/` outcome-level.
- **Board sync (`tickets/INDEX.md`):**
  - `Ready` holds strictly **agent-actionable** work (row order reflects urgency; keep `Next action` crisp). Order actively worked tickets at the top and prefix `Next action` with `In progress:` so coordinators, swarm workers, and fresh sessions can spot in-flight work without adding a separate status or lock.
  - `Blocked / paused` holds true external dependencies and unresolved human decisions—including human approvals, copy/design sign-offs, and product calls that block the agent's own scoped work. Never leave human-gated items under `Ready`, so periodic cross-repo check-ins can scan `Blocked / paused` cleanly. Record who or what is awaited, when it was raised, and the exact unblock condition.
  - Out-of-scope human actions (deploying, signing, or target-OS/hardware manual tests the agent cannot execute) do **not** block closing.
  - Keep `Updated` current on both the board and the ticket.
- **Metadata hygiene:**
  - Keep `Area` to **1–2 coarse lowercase tokens** (never file lists—`- **Files:**` carries exact paths).
  - Keep `- **Files:**` updated with key paths so future sessions can read files directly without searching. Add `Related:` links selectively—only when a link warns a future reader (depends on, extends, or supersedes)—and always add the reverse link when doing so (avoid long unreciprocated link lists).
  - Keep `tickets/` strictly concise Markdown. Never store large logs, screenshots, or binary/build/test bundles (e.g., `.xcresult`) inside `tickets/`.
- **Append-only log:** Timestamp entries with `date '+%Y-%m-%d %H:%M'` and append `- YYYY-MM-DD HH:MM — <exact-model-id> — <entry>` lines to `## Log` recording user direction, decisions, rejected options, and verification evidence. Use lowercase hyphenated exact model IDs when known (e.g., `claude-opus-5-5`, `gemini-4-neon`, `gpt-6-astra`). Never invent generic role or harness placeholders (e.g., `execution-model` or the tool/harness name); if the runtime genuinely does not expose a model ID, write `unknown`.

## 4. Verify, Close, Reopen, and Deprecate

- **Agents own the full ticket lifecycle silently:** Keep a ticket open only while agent-scoped work is active, and close it as soon as every agent-scoped acceptance criterion is checked (`[x]`) with recorded verification evidence and standing project gates plus `git diff --check` pass. Out-of-scope human actions (deploys, signing, or hardware/target-OS manual checks the agent cannot run) are **not** blockers: close the ticket, record the pending human follow-up concisely in `## Log` (and `Outcome` if helpful), and reopen if an issue surfaces later.
- **Closing:** Set `Status: closed`, refresh `Updated`, remove `## Next action` if present, move the row from `tickets/INDEX.md` to the **top** of `tickets/CLOSED.md` (**newest first**) with `Closed`, coarse `Area`, and an `Outcome` of **one crisp sentence (~≤150 chars)** stating what changed or was decided. Retain the ticket file and history.
- **Reopening closed work:** When the user requests another change or reports a bug or gap on closed work, move the ticket from `tickets/CLOSED.md` back to `Ready` in `tickets/INDEX.md` (`Status: open`, refresh `Updated`, add acceptance criteria, and append a `Log` entry)—or open a bidirectionally linked follow-up ticket if the scope is distinct.
- **Autonomous, lossless deprecation:** Deprecation is normal housekeeping that agents perform automatically without asking ticket-admin permission. When the user rejects an approach, drops a feature, or pivots product direction in conversation (whether a single ticket or an entire superseded prototype era), mark the obsolete tickets `Status: deprecated`, refresh `Updated`, remove `## Next action` if present, append a `## Log` line stating why (`Dismissed: ...` or `Superseded by #NNNN: ...`), remove the row from `tickets/INDEX.md` or `tickets/CLOSED.md`, move the file (`git mv` when tracked and committing, `mv` otherwise) into `tickets/deprecated/` (created lazily on first use—never scaffold upfront), and add a row (`| Ticket | Deprecated | Area | Reason |`) to `tickets/deprecated/INDEX.md`. Never delete or reuse `#NNNN` IDs.
- **Distill before pruning:** Before moving superseded tickets out of active view, distill any still-applicable user rules, ruled-out directions, or retired codenames into `AGENTS.md`, the active direction ticket, or a `## Retired names` section in `tickets/deprecated/INDEX.md`, and update any stale current-scope or project-direction section in `AGENTS.md` so fresh workers never inherit obsolete goals.

## 5. Commits

- **Authorized by default on working branch:** Commit early and often (`#NNNN (wip): description` mid-flight; `#NNNN: description` when complete) rather than hoarding changes for one commit at ticket close. Never push without explicit user instruction. Repositories may explicitly opt out with `ask before committing`. Avoid 1-line typo spam and stage intentionally (never `git add -A` over unrelated work). Standing gates remain required before closing a ticket.
- **Model attribution:** Leave Git `user.name` and `user.email` untouched—never substitute fake model authors (such as `Model <org>`) for Git author or committer metadata. Record the model only in an `Agent: <exact-model-id>` Git trailer on every agent commit (lowercase hyphenated model ID when known, or `unknown` if genuinely unexposed) so history can be filtered and compared by model.

## 6. Adopt Mid-Project, Upgrade, or Reorganize

Run only when asked—do not auto-adopt or auto-migrate during unrelated feature work.

1. Confirm the repository does not rely on an incompatible custom workflow or file-hash check before editing files outside `tickets/`.
2. Copy or refresh `tickets/{INDEX,CLOSED,TEMPLATE}.md`, inspect existing build/test/CI scripts to record real standing verification gates when merging `assets/AGENTS-snippet.md` into `AGENTS.md` (or `CLAUDE.md`), and remove superseded local tracker docs/scripts and dead references.
3. **Mid-project adoption:** Start `#0001` from active/upcoming work—do not backfill past `git log` history into closed tickets. Only distill genuinely open items from scattered TODO/plan docs without fabricating verification history.
4. **Existing trackers:** Normalize `tickets/INDEX.md` (4-column `Ready` / `Blocked / paused`, accurate `Next ticket`) and `tickets/CLOSED.md` (newest-first, 4 columns). Move unresolved human decisions out of `Ready` into `Blocked / paused`, close locally verified work awaiting only out-of-scope human actions, deprecate clearly superseded tickets/eras into `tickets/deprecated/`, and refresh stale project-scope notes in `AGENTS.md`.
