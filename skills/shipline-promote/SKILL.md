---
name: shipline-promote
description: Give an interviewed project a Shipline slot with its ship line, or release a slot. Use when the user types /shipline-promote <project> <slot>, picks a project for the product, client or sandbox slot, or says a project is shipped or should leave its slot.
---

# Shipline promote

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `board_get` for `board.get`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it. Ask every question with the question tool; without one, ask in plain text and wait for the answer. Use the owner's local day for dates: `date +%F`.

## Giving a project a slot

1. Run `shipline op board.get`. If the slot (product, client or sandbox) is held, say by which project and ask whether to release that one first. A slot holds one project.
2. Run `shipline op project.get '{"slug":"<slug>"}'` and take the ship line from its card. If the card has none, run `/shipline-interview` first. The sandbox slot is the exception: it has no ship line and no pressure attached.
3. Confirm the ship line with the owner in their words, then: `shipline op project.promote '{"slug":"…","slot":"product","day":"<YYYY-MM-DD>","shipLine":"…","afterLine":"Show it to one to three real people."}'`. The first next step, "build and run the core flow", is added for you.
4. Move the card's blockers into the lane: `item.add` with `"lane":"blocker"`, three at most. What the owner agreed to cut goes into `ship.update` as `outOfScope`, one per line.

## Releasing a slot

When the owner confirms the ship line is crossed, or takes the project out of its slot:

1. Ask what the project becomes: done, queue, hobby, infrastructure or frozen.
2. `shipline op project.release '{"slug":"…","status":"done"}'`. The ship line and items stay as the record.
3. Record what happened in the owner's words with `answers.add`.
