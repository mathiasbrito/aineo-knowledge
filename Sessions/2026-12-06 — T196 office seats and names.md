---
date: 2026-12-06
author: Mathias Santos de Brito, with Claude (implementer agent)
branch: feature/t196-office-seats-and-names
tags: [session, aineo, office, T196]
---

# 2026-12-06: T196, office seats and names

**Author:** Mathias Santos de Brito, with Claude (implementer agent)
**Branch:** `feature/t196-office-seats-and-names` (off dev 2fb6bf21)
**Commits:** `9911a006`, `aaaf8a7a` on `dev` (PR #459); released in `v0.2.123` (PR #460, `main` `dba11803`)

## Links
- [[Projects/aineo]]
- Wave 21 (prompt-driven, D30)
- Rests on: D30 (small-fix test cadence), D29 (newest Neovim), the office's passive-information rule (the user's words in the T196 brief), A617 (no two agents at one desk), 75b72dce (put an agent with no place on a free floor cell near the door)

## What was done
- **Seating.** `office_scene/seating.lua` hands out desks in arrival order over the desks the current layout has. An agent keeps a desk that still exists. The others take the lowest free desk while one is left. The director re-seats on every update and resize, and sends an agent at a desk step to its new desk. Plates, monitors and screens go by the desk. Colour still goes by the place.
- **Extras.** A subagent without a desk sits at none: it does not borrow a desk. It stays drawn on the floor and in the status list. `waiting_note.lua` writes `+N more` at the right end of the plan's last row, only when the note fits and none of its cells is wall or has a character on it.
- **Names.** `subagents.lua` reads the meta file's `agentType`: on `subagent_started`, or later through a new one-time `subagent_typed` signal. The tracker carries it as `Agent.agent_type`. `agent_names.lua` and `first_names.lua` (60 names) give each subagent a stable first name: djb2 hash of the id, the next free name on a clash, kept while the agent stays. Labels read `Name · type`, with the type cut first and the name shown alone when no letter of the type fits.
- **Docs.** `doc/aineo.txt` gains `*aineo-office-names*` and has `*aineo-office-desks*` rewritten. The README's office section was updated.

## Decisions
- **Spec conflict:** the brief says "extras are not drawn at a desk". I implemented this as "they sit at no desk and stay on the floor", not "they are drawn nowhere". Hiding them broke `test_office_default_states` "subagents arriving together are all drawn, in 60x24 and in 100x40" (75b72dce), because the default office shows one desk or none at those sizes. The user may prefer hiding; it is a one-line switch in the director.
- A617's borrowing (an empty desk, or an idle agent's) now applies only to the main agent. Two tests were rewritten around the main agent. One pins the opposite for a subagent. "leaves the empty desk another such agent is at to it" was removed and replaced by "seats the next agent that waits at the desk an agent leaves".
- Pack format unchanged: the `name` area is 20 cells wide in `default` and `space_station`, which is enough.
- The status list's name column is still 9 cells, so it shows `Diego · n`. Widening it would move the activity column; left as an open thread.

## Arrived green
Listed with their killing mutants in the PR body (`pr-body-t196.md`). Every kill counted is by assertion. M21 crashed and was replaced by M21b. M22 survived until the "told once" pin was added.

## Mutant table
M1–M22 as in the PR body. All are killed by assertion except M21 (crash; M21b kills by assertion). M22 kills 3 of 3 runs after the pin.

## Open threads
- Confirm with the user whether extras should be hidden instead (the spec conflict above).
- The status list's 9-cell name column truncates the type.
- `agentType` is assumed to be the type Claude Code shows. The recorded fixture has `"Explore"`; no other version has been checked.

## Task lines
- T196: done, merged 2026-12-06 (PR #459 into `dev`), released in `v0.2.123` (PR #460, `main` `dba11803`), on `feature/t196-office-seats-and-names` (2 commits, b6d6f5ed and 41403c44 before rebase). Re-seating, `+N more`, first-name and type labels, docs. Spec conflict reported: extras stay on the floor at no desk rather than hidden; awaiting the user's confirmation.

## Commits

On `dev`, rebased by PR #459:

- `9911a006` Seat the office's agents at the desks shown, and name them by type
- `aaaf8a7a` Pin that a subagent's late type is told once

Release: `v0.2.123`, `main` `dba11803` (PR #460). The orchestrator's whole-suite verification on the branch's tree: Fails (0). The spec conflict (agents beyond the desks stay drawn on the floor rather than hidden) was reported to the user, who answered "merge and release".
