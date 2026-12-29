# Shipline

Shipline keeps track of which project the owner is finishing. This folder's place in it arrives at
the start of a session as a note (the ship line, the open blockers, the next step). Its
operations are the tools of the MCP server `shipline`; `shipline op NAME 'JSON'` does the same
from a shell.

## Skills

Each is a skill of this plugin. When the owner names one, with or without a slash, load it and
follow it. They are listed here because skills past the skill budget are dropped, and these
should stay findable.

| Skill | What it does |
|---|---|
| `shipline-today` | The daily check-in: energy, the next step, where yesterday's commits went, and the owner picks today's step. |
| `shipline-handoff` | End of a session: updates the lanes, writes the handoff, and says whether the session moved toward the ship line. |
| `shipline-add <text>` | Puts the text, word for word, on the backlog of the project this folder belongs to. |
| `shipline-project` | Adds this folder as a project: in the queue, not yet pulsed. |
| `shipline-pulse` | Turns folders into projects and records the owner's reaction to each. |
| `shipline-interview` | The full interview of a project, run here, where the code can be read. |
| `shipline-promote` | Gives a project a slot with its ship line, or releases one. |
| `shipline-order` | Proposes an order for the backlog from the owner's own answers. |
| `shipline-extract` | Finds what was deferred, half-built, mocked or left open in the project's docs, memory files and session transcripts, checks it against the code, and proposes what is still pending to the project's inbox. |
| `shipline-draft` | Drafts a launch post for a project the way the owner writes. |
| `shipline-fix` | Fixes one item marked Agent ready on a dedicated git branch, runs the tests, and moves it to Done with its commit. |

## Rules that hold in every mode

- The owner's answers are recorded word for word, and only answers the owner gave in this
  conversation. Never answer a pulse, a check-in or an interview question for them.
- Nothing here is a score. Do not rank projects by commits, code size or stars.
- Giving or releasing a slot, changing a ship line, moving a project to done, deleting an item and
  setting the order of the backlog are the owner's decisions. Make them only when the owner asks.
- In Plan mode, and before any change in Execute mode: `shipline-today`, `shipline-pulse`,
  `shipline-interview` and `shipline-order` ask their questions through `ask_question`, one at a
  time, and record nothing until the owner has answered.
- Work you find yourself goes to the project's inbox with `inbox_propose`; the owner files it.
