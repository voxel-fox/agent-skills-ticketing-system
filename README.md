# agent-skills-ticketing-system

A pure-Markdown, zero-dependency local ticketing skill (`local-tickets`) for AI coding agents.

## What this is (and isn't)

`local-tickets` is an under-the-hood work tracker for coding agents—not a board humans have to monitor or groom. It turns conversational direction into crisp, reviewable briefs and durable receipts across sessions, models, and orchestrated worker runs while protecting human focus from ticket-admin noise.

**Non-goals:**
- **No runtime, CLI, or database:** Plain Markdown files only, with zero external dependencies.
- **Not a replacement for verification:** Tickets structure acceptance criteria and record evidence, but they do not substitute for automated tests, CI, or code review.
- **Not for one-off chores or non-Git workflows:** Built for multi-session, Git-backed software (or text/doc) projects where decisions and verification accumulate; skip it for ad-hoc tasks like moving or organizing files.

## Philosophy

Agents are ephemeral; the repository is not. Even in a long-lived orchestrator thread, context compacts and backend workers start fresh with no memory of what was tried, rejected, or verified. `tickets/` keeps one plain-text record of truth in the repo while minimizing tool calls, context reads, and human attention cost:

- **Focus-first silent ownership:** Humans do not edit or monitor `tickets/`. Agents open, update, checkpoint-commit, close, reopen, and deprecate tickets silently under the hood—without ticket-admin check-ins or housekeeping narration.
- **Orchestrator single-writer rule:** In orchestrator/multi-agent runs, only the coordinator edits `INDEX.md`, `CLOSED.md`, `deprecated/INDEX.md`, and mints `#NNNN` IDs (`Next ticket`). Workers treat their assigned ticket as their brief and either report back or append only to that ticket file, eliminating parallel ID collisions and board merge conflicts.
- **Context-economical board vs. archive:** [INDEX.md](skills/local-tickets/assets/tickets/INDEX.md) holds strictly agent-actionable `Ready` work (actively worked tickets ordered at the top with `In progress:` in `Next action`) and true `Blocked / paused` waits (including unresolved human decisions—never parked under `Ready`). [CLOSED.md](skills/local-tickets/assets/tickets/CLOSED.md) stays **newest first** with coarse 1–2 token `Area` values and one-sentence outcomes (~≤150 chars); past ~150 closed rows, agents read the top ~30 rows or search by keyword. `- **Files:**` carries exact paths, and selective bidirectional `Related:` links warn readers when closed work depends on, extends, or supersedes another ticket.
- **Out-of-scope human actions do not block closing:** Once agent-scoped work and local standing gates pass, agents close the ticket and record any pending human deploy, signing, or target-OS/hardware check concisely in `## Log` (reopening if issues arise).
- **Autonomous, lossless deprecation:** When the user rejects an approach, drops a feature, or pivots product direction, agents autonomously distill durable lessons and retired codenames forward (into `AGENTS.md`, the active direction ticket, or `## Retired names` in `tickets/deprecated/INDEX.md`) and move obsolete tickets into lazily created `tickets/deprecated/` without asking permission. Nothing is deleted and IDs are never reused.
- **Lean Markdown only:** Never store large logs, screenshots, or binary/build/test bundles (e.g., `.xcresult`) inside `tickets/`.
- **Checkpoint commits by default:** Working-branch commits are authorized by default (never push without explicit instruction). Agents commit early and often (`#NNNN (wip): ...` mid-flight; `#NNNN: ...` when complete) unless a repository explicitly opts out with `ask before committing`.
- **Exact-model tracking:** Commits leave Git `user.name` and `user.email` untouched and add an `Agent: <exact-model-id>` trailer (lowercase hyphenated model ID when known, or `unknown` if unexposed—never invented harness labels) so history can be filtered and compared by model:

```bash
git log --format="%h %as [%(trailers:key=Agent,valueonly)] %s"
```

## Installation

- **Skills CLI:** `npx skills add voxel-fox/agent-skills-ticketing-system`
- **Clone and symlink:** Clone this repo and symlink `skills/local-tickets` into your agent harness's skills directory (`ln -sfn "$PWD/skills/local-tickets" <skills-dir>/local-tickets`) so updates apply immediately.
- **Per-repo copy:** Copy `skills/local-tickets/assets/tickets/` into `tickets/` and merge [AGENTS-snippet.md](skills/local-tickets/assets/AGENTS-snippet.md) into `AGENTS.md`.

## Example ticket

A short request (`"Export notes as flat Markdown files"`) becomes a scoped, self-contained record:

````markdown
# 0004 — Export notes as flat Markdown files

- **Status:** closed
- **Area:** export
- **Opened:** 2026-12-02
- **Updated:** 2026-12-02
- **Files:** `src/export.py`, `tests/test_export.py`
- **Related:** none

## Description

Add `notes export --dir <path>` to write each note as `<slug>.md` with YAML frontmatter.
Non-goals: nested folder trees, zip archives, or overwriting files without `--force`.

## Acceptance criteria

- [x] `notes export --dir <out>` writes one `<slug>.md` per note with title/tags frontmatter.
- [x] Existing files are skipped with a non-zero exit unless `--force` is passed.
- [x] Unit tests and `git diff --check` pass.

## Log

- 2026-12-02 14:10 — claude-opus-5-5 — Opened from user request ("Export notes as flat Markdown files"). Rejected nested date subdirectories to keep filenames predictable and flat.
- 2026-12-02 14:24 — claude-opus-5-5 — Implemented `src/export.py` and `tests/test_export.py`. Verified: `pytest tests/test_export.py` (6 passed) and `git diff --check` passed. Closed.
````

## Trade-offs & notes

- **Concurrent branches / agents:** Keep `INDEX.md`, `CLOSED.md`, and `Next ticket` single-writer (owned by the orchestrator/coordinator) so parallel worker runs never collide on IDs or merge conflicts.
- **Zero-dependency design:** Keeping `local-tickets` pure Markdown avoids per-repo validation script drift. If a repo needs machine checks in CI, enforce them externally without coupling tickets to a legacy script schema.
- **Zero README context overhead:** Installing via `npx skills add` or symlinking `skills/local-tickets/` only exposes `skills/local-tickets/` to agents—this README is strictly for humans.

## Periodic human-wait check-ins

Because humans do not monitor `INDEX.md`, a lightweight weekly scheduled task in any agent runtime can scan across repositories and surface only what needs human attention—keeping active coding sessions quiet.

Example prompt:

```text
Scan each */tickets/INDEX.md in my projects directory and check `git status --porcelain`
in each Git repo. Surface only items that genuinely need my attention: tickets in
`Blocked / paused` waiting on human decisions/approvals/external unblocks, stale or
superseded items ready to deprecate, and repos with large uncommitted backlogs.
Group by project with at most one short bullet per item and a recommended action
(decide, unblock, deprecate, or leave parked). If nothing needs attention, reply in
one short line that all boards are clear.
```

## License

MIT License — free for commercial and personal use. See [LICENSE](LICENSE).
