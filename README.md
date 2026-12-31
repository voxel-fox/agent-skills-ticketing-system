# agent-skills-ticketing-system

A pure-Markdown, zero-dependency local ticketing skill (`local-tickets`) for AI coding agents.

## What this is (and isn't)

`local-tickets` is a lightweight proxy for a human developer ticket system. It helps coding agents turn conversational prompts into structured, reviewable work, keep state and decisions consistent across sessions and models, and let humans choose between upfront ticket refinement or fast sign-off.

**Non-goals:**
- **No runtime, CLI, or database:** Plain Markdown files only, with zero external dependencies.
- **No project-management bloat:** No story points, time estimates, sprints, or assignees.
- **Not a replacement for verification:** Tickets structure acceptance criteria and record evidence, but they do not substitute for automated tests, CI, or code review.
- **Not for one-off chores or non-Git workflows:** Built for multi-session, Git-backed software (or text/doc) projects where decisions and verification accumulate; skip it for ad-hoc tasks like moving or organizing files.

## Philosophy

Agents are ephemeral; the repository is not. Every fresh session starts with no memory of what was tried, rejected, or verified. `tickets/` keeps one plain-text record of truth in the repo while minimizing tool calls and context reads:

- **Context-economical board vs. archive:** [INDEX.md](skills/local-tickets/assets/tickets/INDEX.md) holds only active work (`Ready` and `Blocked / paused`) alongside `Next action` and `Next ticket`, so an agent can scan open state in one read without listing files or opening every ticket; [CLOSED.md](skills/local-tickets/assets/tickets/CLOSED.md) indexes closed work by `Area` with one-line outcomes, and bidirectional `Related:` links warn readers when closed work is extended or superseded.
- **Agent-owned lifecycle:** Agents open, update, close, and reopen tickets end-to-end—humans don't edit `tickets/` manually. Tickets stay open while work is active, close as soon as acceptance criteria pass, and are reopened by the agent when follow-up changes or bugs are requested.
- **Autonomous, lossless deprecation:** When the user rejects an approach, drops a feature, or pivots product direction, agents autonomously distill durable lessons and retired codenames forward (into `AGENTS.md`, the active direction ticket, or `## Retired names` in `tickets/deprecated/INDEX.md`) and move obsolete tickets into lazily created `tickets/deprecated/` without asking permission. Nothing is deleted and IDs are never reused.
- **Checkpoint commits:** When commits are authorized, agents commit early and often (`#NNNN (wip): ...`) rather than hoarding edits until close, keeping standing gates required before closing a ticket.
- **Exact-model tracking:** Commits leave Git `user.name` and `user.email` untouched and add an `Agent: <exact-model>` Git trailer so history can be filtered and compared by model:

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
- **Area:** export / cli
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

- **Concurrent branches / agents:** `tickets/INDEX.md` is a single shared file, so parallel branches or agents working at the same time may occasionally need a quick merge or re-sync on `INDEX.md`.
- **Optional drift checks:** Agents normally keep the small Markdown files synchronized on their own; on larger repositories, you can add a tiny stdlib script to CI or standing gates to verify ticket `Status:` values match `INDEX.md` and `CLOSED.md`.
- **Zero README context overhead:** Installing via `npx skills add` or symlinking `skills/local-tickets/` only exposes `skills/local-tickets/` to agents—this README is strictly for humans.

## License

MIT License — free for commercial and personal use. See [LICENSE](LICENSE).
