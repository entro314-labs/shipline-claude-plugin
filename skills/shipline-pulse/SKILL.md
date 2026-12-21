---
name: shipline-pulse
description: >-
  The cheap first pass over folders that are not Shipline projects yet, or projects never pulsed: a light read and one gut-reaction question each, four at a time. Use when the user types /shipline-pulse, or asks to triage or pulse more projects from the terminal. The same round exists as a page at /pulse in the app.
---

# Shipline pulse

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `board_get` for `board.get`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it. Ask every question with the question tool; without one, ask in plain text and wait for the answer. Use the owner's local day for dates: `date +%F`.

## Steps

1. Pick the batch: the first four of `shipline op folders.unmapped` (folders the Shipline CLI found that are no project yet, most recently committed first), or the projects the owner names.
2. Ask the day check if today has none yet, and record it with `day.setEnergy`.
3. For each folder write a light read of at most two sentences from its facts only (README lines, last subjects, dates, tag). If `errors` is not empty, say what could not be read. Ask whether folders that look like one product belong together.
4. Add each as a project: `shipline op project.add '{"title":"…","folders":["…"]}'`. A folder the owner says is not a project is skipped; nothing is added on its own.
5. Ask the pulse for up to four projects on one screen: "If you had to open this tomorrow, what is your honest reaction?" with Pull, Neutral, Dread or nothing, Hobby. Then the follow-ups: after dread or nothing, "If this vanished tonight, would you be upset, relieved, or neither?"; after upset, whether that is because they want it out in the world, because of the work already in it, or because other projects depend on it.
6. Record each: `shipline op project.pulse '{"slug":"…","day":"<today>","reaction":"pull|neutral|dread|nothing|hobby","loss":"upset|relieved|neither","reason":"want_out|sunk_cost|others_depend"}'`. The server moves the project where the answers put it.
7. Stop after one batch unless the owner asks for another.

## Rules

- Nothing is built or run in a pulse, and nothing in a project folder is changed.
- Record only the owner's own answer. A "relieved" answer freezes a project and is counted for its day; compost needs it on two different days and is the owner's move to make.
