# Shipline for Claude Code

[Shipline](https://ship.entro314.com) is for people who start many projects and finish few: it
helps you decide which one gets finished, and keeps each work session pointed at its finish line.
This plugin brings it into every Claude Code session.

It needs the [Shipline CLI](https://github.com/entro314-labs/shipline-cli) on the PATH, signed in
and synced. The CLI is what the session hook and the skills talk to.

| Part | What it does |
|---|---|
| Session hook | A session started in a folder of a project that holds a slot is given its working state (ship line, blockers, next steps, last handoff) and asks once before work outside the ship line: parking lot, or change the ship line? Any other project folder gets one line naming the slot |
| `/shipline-add <text>` | Puts the text, word for word, on the backlog of the project the folder you are in belongs to, and goes on with the session |
| `/shipline-project [title]` | Adds the folder you are in as a project: in the queue, not yet pulsed. Without a title it is named after the folder |
| `/shipline-today` | The daily check-in: energy, the next step, where yesterday's commits went, and you pick today's step |
| `/shipline-handoff` | End of a session: updates the lanes, writes the handoff, and says whether the session moved toward the line |
| `/shipline-pulse` | Turns folders into projects and records your reaction to each |
| `/shipline-interview <project>` | The full interview, run where the code can be read |
| `/shipline-promote <project> <slot>` | Gives a project a slot, or releases one |
| `/shipline-order` | Proposes an order for the backlog from your own answers, in the session, so it needs no API key. Nothing is set until you say so, and what you did with it is remembered |
| `/shipline-extract <project>` | Finds what was deferred, half-built, mocked or left open in the project's docs, memory files and transcripts, checks it against the code, and proposes what is still pending to the project's inbox. The CLI runs the same skill twice a week when `shipline config extract on` is set |
| `/shipline-draft <project>` | Drafts a launch post for a project the way you write, from a voice file on your computer and the project's ship line and launch kit (`~/.config/shipline/voice.md`, or a path you give). The file is read in the session and stored nowhere; nothing is posted and nothing is written to Shipline |
| `/shipline-fix [project]` | Fixes one item marked Agent ready on a dedicated git branch, runs the tests, and moves it to Done with its commit (it reads `items.agentQueue`) |

## Install

The CLI first, then sign in and say where your projects are:

```bash
brew install --cask entro314-labs/homebrew-tap/shipline
shipline login
shipline roots add ~/code
shipline sync
```

Without Homebrew: `curl -fsSL https://raw.githubusercontent.com/entro314-labs/shipline-cli/main/install.sh | sh`.

Then the plugin, in Claude Code:

```
/plugin marketplace add entro314-labs/shipline-claude-plugin
/plugin install shipline@shipline
```

Every skill works through `shipline op`, so it makes the same moves as the pages of the app,
under the same rules.

## Codex

```
git clone https://github.com/entro314-labs/shipline-claude-plugin
shipline setup codex --skills shipline-claude-plugin/skills
```

It gives Codex what the plugin gives Claude Code: the session hook (in `~/.codex/hooks.json`),
Shipline's MCP server (in `~/.codex/config.toml`, signed in through `shipline mcp-headers`), the
skills (linked into `~/.agents/skills`, where Codex looks) and a note in `~/.codex/AGENTS.md` that
names them, because Codex lists only as many skills as fit its budget. `--skills` can be left out
when the plugin is installed for Claude Code on the same computer. Three things differ:

- Codex runs a new hook only after you trust it: start `codex`, type `/hooks`, trust the Shipline
  entry. Until then no session note appears.
- Codex's commands cannot reach the network unless you allow it, so there the skills use the MCP
  tools (`board_get` for `board.get`) in place of `shipline op`. Each skill says so.
- Codex has no slash commands for skills: type `$shipline-today` or `$shipline-add <text>`, or just say "shipline today".

`shipline extract --with codex` reads with Codex; see the CLI's README for what that sends where.
Checked with Codex 0.171 on 2026-11-23: the MCP sign-in, extraction on a test project, and the
setup files. The session note needs your trust step and was not seen in a live session.

## Antigravity

```
git clone https://github.com/entro314-labs/shipline-claude-plugin
agy plugin install ./shipline-claude-plugin
```

It needs Shipline CLI 0.7.0 or newer: `shipline mcp` and `--format agy` are not in earlier ones.

This folder is an Antigravity plugin as well: `.antigravity-plugin/plugin.json` is its manifest,
`hooks.json` at the root its session hook, `mcp_config.json` its MCP server and `rules/AGENTS.md`
a rules file. Three things differ from Claude Code:

- The session hook prints JSON (`shipline hook session-start --format agy`), which is what
  Antigravity adds to a conversation; plain text it drops.
- The MCP server is started as `shipline mcp`: Antigravity cannot ask a program for a sign-in
  header, so the CLI passes the requests on with this computer's sign-in.
- Antigravity lists only as many skills as fit its budget, so `rules/AGENTS.md`, which it always
  reads, names the eleven and says that their questions go through `ask_question`.

`agy plugin validate` reports two warnings for `.mcp.json` and `hooks/hooks.json`: they are
Claude Code's files, which Antigravity ignores. Checked with agy 1.6.3 on 2026-12-23 by its
validator (1 hook, 1 MCP server, 1 rule, 11 skills), and installed on 2026-12-29, where its hook
command and `shipline mcp` were run by hand; not yet seen in a live session.

## Gemini CLI

```
git clone https://github.com/entro314-labs/shipline-claude-plugin
shipline setup gemini --skills shipline-claude-plugin/skills
```

It needs Shipline CLI 0.7.0 or newer, which is where `setup gemini` and `shipline mcp` are. It
merges the session hook (`shipline hook session-start --format gemini`) and the MCP server
(`shipline mcp`) into `~/.gemini/settings.json` and links the skills into `~/.agents/skills`,
which Gemini CLI reads. `--remove` takes out what it added. Written from Gemini CLI's
documentation on 2026-12-23 and not run in Gemini CLI.

## Other agents

The skills are plain `SKILL.md` files, so any agent that reads skills can follow them: link the
folders under `skills/` where it looks for skills, connect it to the MCP server below (or start
`shipline mcp` as its MCP command), and add one line to its standing instructions when it has no
session hook of its own:

```
At the start of a session run `shipline hook session-start` and follow what it prints.
```

`shipline extract` runs Claude Code or Codex and no other agent, and reads the sessions of all
four. Antigravity and Gemini CLI are not offered as readers: in a test on 2026-12-23 an
Antigravity session run without a person could not be held to reading only, and Gemini CLI's
plan mode leaves itself in a run nobody watches. The skills say "the question
tool"; an agent without one asks in plain text.

## MCP server

The plugin also connects Claude Code to Shipline's MCP server (`.mcp.json`): every operation of
your account as a tool, such as `board_get`, `item_add` or `inbox_propose`, with the rules above
told to the model once. It signs in with the CLI's own token through `shipline mcp-headers`,
so no token is written into a configuration file. Set `SHIPLINE_URL` to use another instance.

Without the plugin:

```
claude mcp add-json shipline '{"type":"http","url":"https://ship.entro314.com/mcp","headersHelper":"shipline mcp-headers"}'
```

## License

LGPL-3.0-only. See [LICENSE](LICENSE) for the GNU Lesser General Public License, version 3, and [COPYING](COPYING) for the GNU General Public License it builds on.
