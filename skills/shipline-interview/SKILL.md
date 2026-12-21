---
name: shipline-interview
description: >-
  The full Shipline interview for one project, run from the terminal where the code can be read: a read-only reality check, then seven questions one at a time, ending in an updated card. Use when the user types /shipline-interview <project>, asks to interview or re-interview a project, or to evaluate whether a project is ready to ship.
---

# Shipline interview

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `board_get` for `board.get`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it. Ask every question with the question tool; without one, ask in plain text and wait for the answer. Use the owner's local day for dates: `date +%F`.

The evaluation is an interview, not a score. You read the code and say what exists; only the owner can say whether the project still matters and what it costs to open. No scores, percentages or rankings: commit counts, lines of code, stars and installed packages are not signals of value.

## Quick check

When the owner asks for a quick check (`/shipline-interview <project> quick`), and the project is not on the shortlist, holds no slot and has no interview summary yet (`shipline op project.get` shows that), ask three questions in place of the seven below, after the same read of the facts: what the project is to them now (offer the kinds of "shipped" that fit, several may apply), who the first real person other than them is, and what happens if they leave it for 30 days. Record the answers with `answers.add`, then write the summary with `card.set`: the kinds, the first person, the cost of waiting, and a line `Depth` saying "Quick check: three questions, no ship line yet." Propose no ship line and no blockers. For any other project, say that it gets the full interview and run that.

## Steps

1. **Collect facts.** Run `shipline op project.get '{"slug":"<slug>"}'` for its folders and earlier answers, then `shipline scan <folder> --github` for each folder. Trace the one core user journey by reading: where it works, where it dead-ends, uses mock data or hits a TODO. Check the live address if there is one. Installed is not wired: a payment package counts only when a price, a handler and a button are connected. Read failing workflow runs before saying anything about what blocks a release.
   Then run `shipline op history.get '{"day":"<today>"}'`. Its `summary`, when there is one, is a few sentences on what the owner chose before in Shipline. Read it silently: use it to pick the options you offer in Q3 and to notice when an answer goes against what they chose before. Do not quote it, count from it or comment on it.
2. **Write the evidence** with `evidence.add`: what was read, what was run, what was only inferred, and what could not be checked. A search that errored is "could not be checked", never "not found". Nothing is built or run unless the owner asks.
3. **Ask the questions, one per call.**
   - Q0. Open with four lines of what you found, then: "Did I read this right, or has what you want from this project changed?" Include a "Stop for today" option.
   - Q1. "What does shipped mean for this project?" More than one may apply: product (a stranger can get it and pay), oss (public repository, licence, a README that gets a stranger running, a release), public (live and free, shown once), personal (works reliably for me), client (the client accepted it), infrastructure (its dependents ship), experiment (the question it was built to answer is answered). Offer the four your read makes most likely and name the rest.
   - Q2. "Who is the first real person, other than you, who uses or would use this?"
   - Q3. "Which parts of getting this in front of people make you want to fix or refactor something else instead?" Offer options that fit this project. They are the owner's pick among what you offered; say so if you summarise them later.
   - Q4. Propose the ship line for the kind from Q1 (one sentence a stranger could check), at most three blockers, and what to cut until the line is crossed. The owner edits it.
   - Q5. "With that ship line, how heavy does finishing feel: one low-energy afternoon, a few focused sessions, or a mountain?" State your own estimate next to the question, and name any gap afterwards.
   - Q6. "If you do not touch this for 30 days, what happens?"
   Push back once when an answer contradicts what you read.
4. **Record the answers** verbatim with `answers.add` (one entry per question). On a re-interview, say what changed since the last dated block.
5. **Set the card** with `card.set`: `shippedMeans` from Q1, and fields in this order: First person, Ship line, Blockers, Cuts, Avoidance item, Weight (owner's answer, your estimate, the gap), Energy fit, Cost of waiting.
6. **Open items you found** (bugs, deferred work, open questions in the project's docs) go to the project's inbox with `inbox.propose`: each with its `kind` and the `source` file it was found in. Items the project already has, or the owner deleted before, are skipped. The owner files, parks or deletes each.

## Rules

- A correction to something already told to the owner is said to the owner and added to the evidence.
- The interview changes nothing inside project folders. Giving the project a slot is a separate move: `/shipline-promote`.
