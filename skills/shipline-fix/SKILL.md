---
name: shipline-fix
description: Picks up open items marked "Agent ready" for the current project (bugs or self-contained tasks), solves one on a dedicated git branch, verifies tests, commits the fix, and moves the item to Done with its commit SHA. Use when the user types /shipline-fix or asks an agent to work through delegated bugs or agent-ready items.
---

# Shipline fix

The owner marks self-contained bugs and tasks as **Agent ready** in Shipline so a coding agent can pick them up and solve them cleanly without touching unrelated work or the ship line.

In Claude Code, run operations through `shipline op NAME 'JSON'`. In Codex (where shell commands have no network), call the matching Shipline MCP tool (`items_agentQueue`, `item_claim`, `item_move`, `item_add`).

## 1. Read the agent-ready queue

1. Identify the current project slug (`shipline where` in the current folder, or use the slug the user passed).
2. Read delegated items: `shipline op items.agentQueue '{"slug":"<slug>"}'` (or `items_agentQueue`).
3. If the queue is empty, say so clearly and stop — never invent work or pull non-agent-ready items without asking.
4. If multiple items are queued and the user did not name one, pick the highest-priority item (`blocker` → `bug` → `next` → `backlog`) or let the user confirm which one to tackle. Leave out the ones whose `claimedBy` is not null: another agent holds them.
5. Take the item before you start: `shipline op item.claim '{"itemId":"<id>","by":"<the agent and the computer, e.g. Codex on the laptop>"}'`. If it is refused because another agent took it, say what it printed and pick another. A claim lapses after four hours; if you stop without finishing, give the item back with `item.release`.

## 2. Work safely on a branch

1. Check `git status`. Never overwrite uncommitted work.
2. Create or switch to a dedicated branch for the fix (e.g. `fix/<short-slug>`). **Never push directly to `main` or modify the project's ship line.**
3. Reproduce the bug or verify the requirement, implement the minimal clean fix, and run the project's typecheck/lint/test suite.
4. Commit the verified change with a clear commit message.

## 3. Report back to Shipline

- If the item is fixed and verified (and the project holds a slot so `done` is open):
  - Move the item to Done with the commit SHA and what you ran to check it:
    `shipline op item.move '{"itemId":"<id>","lane":"done","commit":"<sha>","verified":"<the checks you ran and how they came out, e.g. pnpm test: 41 passed>"}'`
- If the project does not hold a slot (so `done` is unavailable) or the fix still needs human review:
  - Keep the item in its lane, leave `agentReady` off if blocked on a human decision (`item.agentReady '{"itemId":"<id>","agentReady":false}'`), and summarize the branch name, commit SHA, test results, and any open question.

## Rules

- Only work on items explicitly marked `agentReady: true`.
- Never alter the ship line, release a slot, or delete items.
- Always run verification tests before moving an item to `done`, and say in `verified` what you ran. Never write there what you did not run.
