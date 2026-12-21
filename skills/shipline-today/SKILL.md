---
name: shipline-today
description: >-
  The daily Shipline check-in: energy today, the next step and last handoff of the project in a slot, one line on where yesterday's commits went, and the owner picks today's one step. Use when the user types /shipline-today, acts on the daily Shipline reminder, or asks what to work on today.
---

# Shipline today

Every change goes through `shipline op NAME 'JSON'`; `shipline ops` lists the operations with their rules. Where your commands cannot reach the network (a sandboxed agent) and the Shipline MCP tools are connected, use the tool of the same name instead, with `_` for the dot: `board_get` for `board.get`. A broken rule is printed in words and exits 1: tell the owner what it said and do not work around it. Ask every question with the question tool; without one, ask in plain text and wait for the answer. Use the owner's local day for dates: `date +%F`.

## Steps

1. Run `shipline op state.get`. It has each project in a slot with its ship line, items by lane and last handoff, and `lastCheckIn`. Leave out steps whose `snoozedUntil` is later than today when showing or offering next steps.
2. If `lastCheckIn.day` is today, show that check-in and stop.
3. Ask the day check: energy today, low, medium or high. Record it with `shipline op day.setEnergy '{"day":"<today>","energy":"<answer>"}'`.
4. Run `shipline drift`.
5. Show, in this order and nothing more: the project in a slot and its ship line; its last handoff; its next steps; the drift sentence exactly as printed. Do not comment on the drift sentence.
6. Run `shipline op prompt.get '{"day":"<today>"}'`. If it prints `null`, go on. Otherwise it is the one thing the app noticed (days of commits in another project, a slot nobody touched for a week or more, or the same step picked several times; its `bar` is how many that takes for this owner, higher after they said it was fine before): say the fact in one sentence, with its numbers and no judgement, and ask what the owner wants: it is fine, set the slot's project aside for a week, or ask again tomorrow. Record the answer with `shipline op prompt.answer '{"signal":"<signal>","slug":<the prompt's slug or null>,"choice":"fine|snoozed|later","snooze":"<slug to set aside, only with snoozed>","day":"<today>"}'`. For `elsewhere` the project to set aside is `holder.slug`; for `slot_idle` it is `slug`. Do nothing else about it: swapping the slot is the owner's move.
7. Run `shipline op history.get '{"day":"<today>"}'`. Its `summary`, when there is one, is a few sentences on what the owner chose before. Read it silently and use it for one thing: which step to offer first. Do not quote it, count from it or comment on it.
8. Ask one question: which step is today's? Offer the next steps, low-energy ones first when energy is low, plus "Not today". "Not today" is a complete answer; record it and say nothing more about it.
9. Record it: `shipline op day.checkIn '{"day":"<today>","step":"<the owner's choice, verbatim>","drift":"<the drift sentence>"}'`.
10. If the owner picked a step and the current folder belongs to that project, start on it. Otherwise say which folder to open.

## Rules

- No streaks, no counts of missed days, no remarks about yesterday. A skipped week costs nothing.
- If no project holds a slot, say so and point to the board to start finishing one.
