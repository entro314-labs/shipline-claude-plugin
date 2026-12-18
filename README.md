# Shipline for Claude Code

[Shipline](https://ship.entro314.com) is for people who start many projects and finish few: it
helps you decide which one gets finished, and keeps each work session pointed at its finish line.
This plugin brings it into every Claude Code session.

It needs the [Shipline CLI](https://github.com/entro314-labs/shipline-cli) on the PATH, signed in
and synced. The CLI is what the session hook and the skills talk to.

| Part | What it does |
|---|---|
| Session hook | A session started in a folder of a project that holds a slot is given its working state (ship line, blockers, next steps, last handoff) and asks once before work outside the ship line: parking lot, or change the ship line? Any other project folder gets one line naming the slot |
| `/shipline add <text>` | Quick capture: puts the text, word for word, on the backlog of the project the folder you are in belongs to, and goes on with the session |
| `/ship-today` | The daily check-in: energy, the next step, where yesterday's commits went, and you pick today's step |
| `/handoff` | End of a session: updates the lanes, writes the handoff, and says whether the session moved toward the line |
| `/ship-pulse` | Turns folders into projects and records your reaction to each |
| `/ship-interview <project>` | The full interview, run where the code can be read |
| `/ship-promote <project> <slot>` | Gives a project a slot, or releases one |
| `/ship-order` | Proposes an order for the backlog from your own answers, in the session, so it needs no API key. Nothing is set until you say so, and what you did with it is remembered |
| `/ship-extract <project>` | Finds what was deferred, half-built, mocked or left open in the project's docs, memory files and transcripts, checks it against the code, and proposes what is still pending to the project's inbox. The CLI runs the same skill twice a week when `shipline config extract on` is set |
| `/ship-draft <project>` | Drafts a launch post for a project the way you write, from a voice file on your computer (`~/.config/shipline/voice.md`, or a path you give) and the project's ship line and launch kit. The file is read in the session and stored nowhere; nothing is posted and nothing is written to Shipline |
| `/ship-fix [project]` | Reads items explicitly marked **Agent ready** (`items.agentQueue`), fixes one on a dedicated git branch, runs tests, and moves it to Done with its commit SHA |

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
- Codex has no slash commands for skills: type `$ship-today` or `$shipline add <text>`, or just say "ship today".

`shipline extract --with codex` reads with Codex; see the CLI's README for what that sends where.
Checked with Codex 0.171 on 2026-11-23: the MCP sign-in, extraction on a test project, and the
setup files. The session note needs your trust step and was not seen in a live session.

## Other agents

The skills are plain `SKILL.md` files, so any agent that reads skills can follow them: link the
folders under `skills/` where it looks for skills (Antigravity: `~/.gemini/config/skills`), connect it to the MCP server
below, and add one line to its standing instructions, since it has no session hook of its own:

```
At the start of a session run `shipline hook session-start` and follow what it prints.
```

`shipline extract` runs Claude Code or Codex and no other agent. The skills say "the question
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
