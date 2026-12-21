---
name: shipline-add
description: >-
  Quick capture into Shipline from inside a session. "/shipline-add <text>" puts the text, word for word, on the backlog of the project the current folder belongs to, without starting on it. Use when the user types /shipline-add or $shipline-add followed by a task, or asks to add a task to this project's Shipline backlog.
---

# Shipline add

`/shipline-add <text>` puts a task on the backlog. `shipline add <text>` in a terminal does the same.

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `item_add` for `item.add`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it.

## Steps

1. The text is everything after the command, word for word. Do not reword it, correct it, split it into several items or add detail from the session. With no text, ask for it in one line and wait.
2. Run `shipline where`. It reads the CLI's local cache, so it needs no network. Take `project.slug` and `project.title`. If it fails (the folder is outside the configured roots, or nothing was synced yet), say what it printed and stop. If `project` is `null`, say that the folder is not a project in Shipline yet and that `/shipline-project` adds it, and stop: do not pick another project and do not make one.
3. Add the item: `shipline op item.add '{"slug":"<slug>","lane":"backlog","text":"<text>"}'`. The text goes in as a JSON string, so escape `"` and `\` in it, and mind that an apostrophe ends a single-quoted shell argument.
4. Answer in one line: the text and the project it went to. Then go on with what the session was doing. Do not start on the task, and do not move or mark the item: where it goes from the backlog is the owner's move.
