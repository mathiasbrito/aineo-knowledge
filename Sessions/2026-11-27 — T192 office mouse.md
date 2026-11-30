---
date: 2026-11-27
author: Mathias Santos de Brito, with Claude (implementer agent)
branch: feature/t192-office-mouse
tags: [session, aineo, office, T192]
---

# 2026-11-27: T192, the office mouse

**Author:** Mathias Santos de Brito, with Claude (implementer agent)
**Branch:** `feature/t192-office-mouse`, off `dev` at `e946f58d`

## Links
- [[Projects/aineo]]
- [[Planning/aineo — office screensaver]] (the office's plan: the office rule that it is driven only by passive information from Claude)
- The wave 21 brief for T192 (the orchestrator's dispatch; the user's words are quoted there)

## What was done
In the default office, a mouse now lives in an arched hole in the baseboard, beside the printer (moved there at the user's word after the preview frames). It hides there for 40 to 80 s, peeks out for 3 to 6 s, and now and then ventures out: it peeks, scurries to a crumb, sniffs, nibbles and goes back in. The chances are 6, 3 and 1, which makes an outing every few minutes and a peek more often. If the cat is awake and comes within 20 cells, it chases the mouse back in at a run, sits beside the hole staring at it for 3 to 5 s, and goes back to its own life. Agents and subagents within 10 cells, working ones included, start, show `!`, run out of reach and come back once the mouse is home. They come back to the random activity they had picked if nothing they are asked for has changed, and otherwise to what their state asks for by then. While an agent is frightened, the status list keeps saying what its state asks for. This is animation only: nothing new is read from Claude and nothing is invoked.

The work came in seven commits:
1. **Engine and pack format.**
   - New pack fields:
     - on a character: `chases`, `scared_of` and `lives_in`, plus the kind `mouse`, with `how_many` now valid for every animal;
     - on a pose: `asleep`;
     - on a step: `runs` and `follow = 'the_one_it_chases'`;
     - on an activity: `who = 'mouse'`.
   - The director's cats became animals: one life per kind named in `who`, reusing the cat's own random life, visits and relocation.
   - New file `office_scene/encounters.lua` handles the chase, the scare and the return. The fright reuses the interlude that the mess and the puddle already play, and the chase reuses following with a second target.
   - The new spot `away_from_what_scared_it` is a ring of cells just out of reach, chosen by walking.
   - A character whose `lives_in` spot is missing from its floor is not drawn. The check tells this only when the pack describes that character itself, and it skips the activities of kinds the pack does not draw.
2. **The default pack.**
   - Original art: `mouse_hole`, `mouse_hiding`, `mouse_peeking`, `mouse_walk`, `mouse_sniff` and `mouse_nibble`.
   - Floor letters `h` (the hole and its `mouse_hole` spot) and `k` (`near_the_mouse_hole`).
   - The `fright` effect, the cat's chase, and the agents' fear.
   - The spot `next_to_the_one_it_chases`, so the cat stares from beside the one it chased.
   - The space station gets its own `frightened`, `cowering` and `staring` poses, built on its own standing pose. They are never played there, but they keep its rule that it draws in its own art.
   - `:Aineo office states` now lists each animal's life and the chases and scares.
   - Help: a new section `aineo-office-mouse`, plus updated tables. The README is updated too.
3. **Two test fixes.** The final mutant run found two survivors, and both are now killed (see the table).
4. **The hole moves beside the printer.** The user asked for this on seeing the preview. The hole is now at baseboard column 100 and the crumb at row 17, column 97, within 10 cells of the desk there. The default-pack files, the scene file and the doc test were re-run green.
5. **Fix round: the desk-runs stories hold the mouse in its hole.** With the hole beside the printer, the orchestrator's whole-suite run failed `test_office_desk_runs` "…stays at its desk from the end of its first run": the first moment read `beside_desk`. The root cause was measured. The subagent took fright at 8.5 s at the mouse out at the crumb on its own random `venture_out_of_the_hole`, within 10 cells of desk 2, and it was still away at 13 s. With the scare removed, the case passes. This is the feature working on a life the story does not script: noise, not a regression. The stories now leave the mouse only `stay_in_the_hole`, the same life filter the office tests use to pin the cat, and the assertion stays exact. With the filter disabled, the case fails exactly as it did.
6. **The mouse in the preview.** The user saw the frames and asked for this ("ok, add to the preview"). After its 24 states, `:Aineo office preview` now plays one scene for each character of the pack that lives in a spot and has an activity of its own that leaves it: for the default pack, `25/25 · mouse`. In it, the main agent and `explore` work at their desks, the mouse is asked to play `venture_out_of_the_hole` from the start, and from a third of the scene on the cat is asked to play `chase_the_mouse`. A pack with no such character keeps 24 scenes (the space station).
   - The engine change: `stage.advance(agents, now, asked)` and `director.update` take the activity each kind of animal is asked to play, and the animal plays it as its wanted activity.
   - A `the_one_it_chases` step that starts before any chase has begun runs after the nearest character out on the floor of a kind it chases, and lasts until that one is home rather than until it stops. The natural chase is unchanged: the mouse is running home, so it ends when the mouse gets there.
   - A probe of the real preview over the default pack showed the whole scene within 9 s: the mouse peeks, comes out, the neighbour takes fright, the cat crosses the lounge, the mouse runs home, the neighbour goes back, and the cat stares.
   - Rejected: a pack field naming the preview's activities. The preview reads the outing and the chase from what the pack already has.
7. **Cleanup.** `outing_of` repeated its caller's home check, which made one mutant equivalent; the check is now made once.

## Decisions
- **Kinds are vocabulary, relations are data.** The engine already knew the `cat` kind by name (`next_to_the_cat`, `who = 'cat'`). The mouse is a kind of the same standing. Who chases whom, who fears whom, and the distances are all pack data. The engine names no mouse and no chase pair.
- **No hole, no mouse.** The space station is based on the default pack, so it inherits the mouse. Without a home on its floor, the mouse is simply not drawn, so its scene and its check are as they were. Rejected: a `false` entry to drop an inherited character, which the format has no other use for.
- **The cat stares from `next_to_the_one_it_chases`**, a spot the engine knows, rather than from a spot on the floor plan. A floor spot would have left the station with a cat activity told never to play.
- **Fright return.** The agent resumes its own random activity only when it was playing one alone and neither its state nor what it is asked for has changed. Otherwise it plays its wanted activity. A new state that arrives during the fright waits until the agent goes back.

## Arrived green, and why
Each of these was pinned by running its killing mutant (see the table):
- The cat does not chase the mouse while it is in its hole; the cat does not chase while it sleeps. Both pin code written with the chase (`is_at_home`, `is_awake`).
- An agent goes back to its own idle activity. Pins `resumes_its_own_life`, written with the return.
- An office without a mouse plays the same. Green by nature; it pins that reactions are keyed by kind.
- The cat runs after the mouse it chases, not after a nearer walker. Pins `target_of`, written with the chase.
- The space station draws no mouse and has no problem. Pins `with_a_home` and the skip for undrawn kinds.
- The cost case with 65 frightened agents. A budget pin. A mutant that raises at the 65th fright proved that all 65 take fright inside the timed window; that was an instrument, not a kill.
- Three pack cases (a chase playing a missing activity, a chase of an unknown kind, a home that is not a name) were green from the previous unit's schema change. They are pinned by the schema itself and were not mutated separately.

## Mutants
All run on the final tree, one at a time, each restored from a pristine copy, against the test files named. Every kill is an assertion; there were 0 crashes.

| Mutant (the literal edit) | Killed by |
|---|---|
| cat ignores the mouse: drop `chase(context, target, time, make_play)` in `encounters.meet` | scene_mouse: 3 cases (the chase; the chased-nearer-walker case; going back after the chase) |
| agents not scared: drop `scare(context, target, time, make_play)` | scene_mouse: 3 (runs from the mouse; goes back to its desk; goes back to its new state) |
| scared agents never return: `is_safe_again` → `return false` | scene_mouse: 4 (each going-back case) |
| a sleeping cat chases: `is_awake` → `return true` | scene_mouse: does not chase the mouse while it sleeps |
| seen at home: `is_out` → `return character.column ~= nil` | scene_mouse: 6 |
| never resumes its own life: `local resumes = false` | scene_mouse: goes back to what it picked to do while idle |
| scared of any kind: `scared_of[target.kind]` → `select(2, next(...scared_of))` | scene_mouse: 2 (incl. the office without a mouse) |
| chases any kind: `chases[target.kind]` → `select(2, next(...chases))` | scene_mouse: 3 |
| status tells the fright: `played[id] = performer.activity` | scene_mouse: is said to do what its state asks for |
| a new state ends the fright: drop the `is_frightened` branch in `director.update` | scene_mouse: goes back, once home, to what the state it is in by then asks for (survived until `aside` moved off the flee ring) |
| running is walking: `RUNNING_CELLS_PER_SECOND = CELLS_PER_SECOND` | scene_mouse: a step that runs |
| the chase follows any walker: `if step.follow == M.THE_ONE_IT_CHASES` → `if false` | scene_mouse: runs after the mouse it chases (survived until that case was added) |
| no cell beside the chased: `if not character.chasing` → `if true` | scene_mouse: the chase case |
| no flee cell: `if not (fright and fright.of.column)` → `if true` | scene_mouse: 2 |
| homeless mouse drawn: `if not character.lives_in or spot_names[...]` → `if true` | pack_mouse: 2; default_mouse: the space station |
| undrawn kinds checked: drop `check.drawn[activity.who] and` | pack_mouse: 2; default_mouse: the space station |
| flee spot unknown to the check: drop `away_from_what_scared_it = true,` | pack_mouse: knows the spot a character that takes fright runs to |
| scare not inherited: `own and own[field] or {}` | pack_mouse: the subagent gets the agent's reactions |
| states tell no lives: `local own = {}` | default_mouse: the states listing |
| asks ignored: drop `ask_animal(...)` in `director.update` | scene_mouse: comes out when the office asks it to; asked to chase, runs after the mouse |
| no fallback target: `return nearest_to_chase(...)` → `return nil` | scene_mouse: asked to chase |
| chase ends when the target stops: `return not encounters.is_out(context, target)` → `return #target.path == 0` | scene_mouse: asked to chase |
| chasers never asked: `if part >= CHASED_FROM` → `if false` | preview: asks the mouse out, and the cat after it |
| chasers asked from the start: `CHASED_FROM = 0` | preview: asks the mouse out, and the cat after it |
| no animal scenes: iterate `{}` | preview: 4 cases |
| animal scenes without a home: `kinds_with(pack, 'lives_in')` → `kinds_with(pack, 'poses')` | preview: 5 cases (equivalent until `outing_of` lost its duplicate check) |
| office passes no asks: drop `open.preview.asked(now)` | preview: asks the mouse out, and the cat after it |
| state scenes ask: `nothing_asked` returns `{ mouse = … }` | preview: asks no animal for anything in the scenes of the states |

## Tests run
Every test file this branch touches, plus every `tests/test_office_*` and `tests/test_entry_office_*` file and `test_doc`: 79 files, 2019 cases, all green before the move. After the fix round (head `3cd9b9f9`), every `tests/test_office_*` and `tests/test_entry_office_*` file and `test_doc` ran again: 79 files, 2019 cases, 0 failures. The three mutants that ran on the default pack (homeless mouse drawn, undrawn kinds checked, states tell no lives) were re-run and are still killed by assertion. No mutant's kill depended on a floor position. `make lint` is clean. The whole suite was not run: this is a regular packet with no push, so that run is the orchestrator's verification.

## Open threads
- **`:Aineo office preview`.** Settled: the user asked for the mouse scene, and it is in (commit 6).
- **"Where it was".** A frightened agent goes back to its activity's own spots, such as its desk. A step with no `at` replays where the agent stands.
- The default `run_from_the_mouse` agent poses are built on `standing`, so they have no startled face. A face of their own would also need the station's art.
- Preview frames were built in the session's scratchpad and not kept.

## Task lines
- T192: **Done 2026-11-27**, merged 2026-11-30 (PR #452 into `dev`), released in `v0.2.120` (PR #453, `main` `e7ba48d2`). A mouse in a hole in the default office's wall, peeking and venturing out. The cat chases it, and the agents fear it within pack-declared distances and come back once it is home, with the status list truthful throughout. Engine: `office_scene/encounters.lua`; pack fields `chases`, `scared_of`, `lives_in`, `asleep`, `runs`, `follow = 'the_one_it_chases'`, `who = 'mouse'`. Docs: `aineo-office-mouse`. The preview shows the mouse in a scene of its own after the 24 states (the user's request).

## Commits
On `dev`, rebased by PR #452:

- `a808beb1` Let a pack's characters chase a mouse and fear it
- `d48b341b` Put a mouse in the default office's wall
- `3d7809b2` Pin the chase's target and the fright's hold on a new state
- `b8a445fc` Move the mouse hole beside the printer
- `5e138e35` Hold the mouse in its hole in the desk-runs stories
- `68b483d6` Show the mouse in a scene of its own in the office preview
- `41f45a24` Keep the preview's home check in one place

Release: `v0.2.120`, `main` `e7ba48d2` (PR #453).
