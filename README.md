# agent-skills-ticketing-system

A pure-Markdown, zero-dependency local ticketing skill (`local-tickets`) for AI coding agents.

## Philosophy

Agents are ephemeral; the repository is not. Every fresh session starts with no memory of what was tried, rejected, or verified. `tickets/` keeps one plain-text record of truth in the repo while minimizing tool calls and context reads:

- **Context-economical board vs. archive:** [INDEX.md](skills/local-tickets/assets/tickets/INDEX.md) holds only active work (`Ready` and `Blocked / paused`) alongside `Next action` and `Next ticket`, so an agent can scan open state in one read without listing files or opening every ticket; [CLOSED.md](skills/local-tickets/assets/tickets/CLOSED.md) indexes closed work by `Area` with one-line outcomes, and bidirectional `Related:` links warn readers when closed work is extended or superseded.
- **Agent-owned lifecycle:** Agents open, update, close, and reopen tickets end-to-end—humans don't edit `tickets/` manually. Tickets stay open while work is active, close as soon as acceptance criteria pass, and are reopened by the agent when follow-up changes or bugs are requested.
- **Checkpoint commits:** When commits are authorized, agents commit early and often (`#NNNN (wip): ...`) rather than hoarding edits until close, keeping standing gates required before closing a ticket.
- **Exact-model tracking:** Commits leave Git `user.name` and `user.email` untouched and add an `Agent: <exact-model>` Git trailer so history can be filtered and compared by model:

```bash
git log --format="%h %as [%(trailers:key=Agent,valueonly)] %s"
```

## Installation

- **Skills CLI:** `npx skills add voxel-fox/agent-skills-ticketing-system`
- **Clone and symlink:** Clone this repo and symlink `skills/local-tickets` into your agent harness's skills directory (`ln -sfn "$PWD/skills/local-tickets" <skills-dir>/local-tickets`) so updates apply immediately.
- **Per-repo copy:** Copy `skills/local-tickets/assets/tickets/` into `tickets/` and merge [AGENTS-snippet.md](skills/local-tickets/assets/AGENTS-snippet.md) into `AGENTS.md`.

## License

MIT License — free for commercial and personal use. See [LICENSE](LICENSE).
