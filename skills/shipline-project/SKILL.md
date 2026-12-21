---
name: shipline-project
description: >-
  Adds the folder of the current session to Shipline as a project: in the queue, not yet pulsed. Use when the user types /shipline-project or $shipline-project, asks to add this folder or this project to Shipline, or acts on the session note that says the folder is not a project in Shipline yet.
---

# Shipline project

`/shipline-project [title]` adds the folder you are in as a project. `shipline project [TITLE]` in a terminal does the same.

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `project_add` for `project.add`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it.

## Steps

1. Run `shipline where`. It reads the CLI's local cache, so it needs no network. If it fails (the folder is outside the configured roots, or nothing was synced yet), say what it printed and stop. If `project` is not `null`, say that the folder already belongs to that project, with its title and status, and stop.
2. The title is the text after the command, word for word. With no text it is `folder` as `shipline where` printed it. Do not ask for one and do not improve it.
3. Add the project: `shipline op project.add '{"title":"<title>","folders":["<folder>"]}'`. The folder goes in exactly as `shipline where` printed it, capitals included: a folder is matched by its exact name. The title goes in as a JSON string, so escape `"` and `\` in it, and mind that an apostrophe ends a single-quoted shell argument.
4. Answer in one line: the title, and that it is in the queue, not yet pulsed. Then go on with what the session was doing. If you used the MCP tool in place of `shipline op`, add that the session note catches up at the next `shipline sync`.

## Rules

- One folder, one project. Do not add other folders that look related: which folders belong together is the owner's call, made on the project's page.
- Adding is all this does: no pulse, no interview and no slot. `/shipline-pulse` records the owner's reaction when they want that.
