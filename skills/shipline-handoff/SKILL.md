---
name: shipline-handoff
description: End-of-session handoff for the project that holds a Shipline slot. Updates its lanes and writes the handoff from what the session changed, and says plainly whether the session moved toward the ship line or drifted. Use when the user types /shipline-handoff, says they are done for the day, or asks to wrap up a session in a project that holds a slot.
---

# Shipline handoff

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `board_get` for `board.get`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it. Ask every question with the question tool; without one, ask in plain text and wait for the answer. Use the owner's local day for dates: `date +%F`.

## Steps

1. Run `shipline where`. If the folder's project is not `active`, say which project holds the slot and stop: there is nothing to hand off.
2. Run `shipline op project.get '{"slug":"<slug>"}'`. Note the ship line, what is out of scope, the items in each lane with their ids, and the last handoff.
3. Collect what changed. In each of the project's folders that is a git repository, run `git log --oneline` since the commits named in the last handoff (or since midnight) and `git status --short`. Use what happened in this conversation too. Do not guess at changes you did not see.
4. Sort every change into one of three piles: closed or advanced a blocker; in scope but not a blocker; out of scope.
5. Say the verdict in one sentence, before anything else: the session moved toward the ship line, or it drifted. If most of the work is in the third pile, say so plainly and without scolding. Name the commits.
6. Update the lanes:
   - A blocker that is verifiably closed: `item.move` it to `done`, and say how it was verified. When a commit closed it, pass it: `"commit":"<short hash>"`, or the address of the commit's page when the project has more than one repository. The board then links the item to it.
   - Next steps: `item.move` finished ones to `done`, and `item.add` new ones to `next`, at most three in the lane, each small enough to start cold. Mark a low-energy one with `"lowEnergy": true`.
   - Every out-of-scope idea that came up: `item.add` to `parking`, one line each. Nothing there is acted on.
7. Write the handoff: `shipline op ship.handoff '{"slug":"<slug>","text":"<today>. <up to three points on what changed>. <the verdict>. Heads: <short hash per repository>."}'`.
8. If no open blocker is left, say that the ship line looks crossed and ask the owner to confirm it as a visitor would see it. Do not release the slot yourself.

## Rules

- Leave the ship line and the out-of-scope list alone. They change only when the owner says so.
- Facts come from git and from what was run. Mark anything else as not checked.
- No streaks, no counts of missed days, nothing about mood.
