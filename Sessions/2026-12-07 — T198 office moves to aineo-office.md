---
date: 2026-12-07
author: Mathias Santos de Brito, with Claude (implementer agent)
branch: refactor/t198-office-moved
tags: [session, aineo, office, T198]
---

# 2026-12-07: T198, the office moves to its own plugin, aineo-office

**Author:** Mathias Santos de Brito, with Claude (implementer agent)
**Branches:** aineo `refactor/t198-office-moved` (base `9e39b01c`, v0.2.124); aineo-office `feature/t198-initial` (new repository, root commit)
**Wave:** 21 (prompt-driven, not a small fix: D26 kept)
**Commits:** `2275740a`, `69a91e03` on `dev` (PR #463); released in aineo `v0.2.125` (PR #464, `main` `e32d990b`); aineo-office `93a570b`, `728cbf0`, `9f5099e`, tagged `v0.1.0`

## Links

- [[Projects/aineo]]
- T197 (the seam: locator, versioned host, boundary test) — step 1 of 2
- The brief: orchestrator dispatch for T198

## What was done

**aineo-office** (new repository): the office's code under the Lua namespace
`aineo_office` — `aineo.office_plugin` → `aineo_office` (with `.settings`,
`.health_report`), `aineo.office` → `aineo_office.office`, `aineo.office_scene`
→ `aineo_office.scene`, `aineo.office_pack` → `aineo_office.pack`,
`aineo.office_states` → `aineo_office.states`. Mechanical renames; no behaviour
change. The host's types (`aineo_office.Host`, `HostCover`, `Area`, `Cover`,
`CoverOptions`, `FollowOptions`, `Follower`, `Signal`, `SignalKind`) are declared
in the entry module, so no annotation names an `aineo.*` type. Packs stay at
`aineo-office/<name>/`. Help: `doc/aineo-office.txt` (top tag
`*aineo-office.txt*`, the 30 moved `aineo-office-*` tags and the 4 `hl-AineoOfficeCard*`
tags; no tag shared with aineo, pinned by its `test_doc.lua`). README with the
lazy.nvim install. Harness: `Makefile` (deps fetch mini.nvim and aineo at pins;
`AINEO_URL` may name a local clone), `scripts/` (runner, minimal init with
`deps/aineo` on 'runtimepath'), the helpers the moved tests use, StyLua,
selene, `.gitignore`. Tests: every `test_office*` file but the host and the
locator tests, the entry-office integration files (their real-office cases),
the office's health section, the office's setting checks (`test_settings.lua`),
the three cheatsheet-and-office cases, a `test_doc.lua`, and the office-side
boundary test (no module of aineo's named by `lua/`; every module under
`lua/aineo_office/`).

**aineo**: the locator requires `aineo_office` and nothing else. The office
homes, packs, office tests and office-only helpers/fixtures are removed. aineo's
tests run without aineo-office; where one needs an office it puts a stand-in
entry module on 'runtimepath' (`tests/helpers/office_stub/`), driven by
`tests/helpers/office_stub.lua`, which records what aineo hands and asks
(offices made and let go, waits, reports, session changes/ends/starts, the tab
handed with its transcript and right side, each word's call, settings rows,
health). New `tests/test_entry_office_words.lua` covers every `:Aineo office`
word, its refusals and its completion through the stand-in. Annotations now name
aineo-owned types (`aineo.entry.OfficeHost`, `aineo.entry.OfficeHostCover`,
`aineo.entry.Office`, `aineo.config.OfficeSetting`). Help chapter 9 shrinks to a
short `*aineo-office*` section; links to moved tags are written `:h <tag>`; the
health chapter gains `Office plugin ~`. README: install with and without the
office; office section shrunk to a pointer.

## Decisions (within the brief)

- **Integration tests of the real office through aineo's entry moved to
  aineo-office**, not kept in aineo against a fetched aineo-office: the brief
  rules out aineo's suite depending on the plugin. aineo keeps the routing
  cases on the stand-in, and gains stand-in versions of the transcript seam
  (the path the tab hands for a named, found, claimed, piped, multibyte-folder
  and traversal session id).
- **The stand-in keeps its records on its module**, not in `_G`: selene's
  `global_usage` refuses `_G`, and no suppression was added.
- **The office-side boundary test checks `lua/` only.** A first version also
  checked the packs; it flagged `author = 'aineo'`, which is data in a file
  read as a literal and never run, so the case measured nothing and was
  dropped. The tests name aineo's modules freely: they run inside aineo.
- **aineo's `Office` health section is the office's own**; aineo's doc says so.

## Tests

Seen red: `test_office_locator.lua` — 7 cases against the old locator
(`finds the entry module aineo_office on the runtime path`: `different values at
key "stand_in", left = nil, right = true`; the four `aineo_office` preload cases
and `finds no office in a module of aineo's own namespace`: `different values at
key "version", left = 1`; `loads the office's entry module when first looked
for`: `left = "aineo.office_plugin", right = "aineo_office"`).

Arrived green (re-homed onto the stand-in; they pin aineo's existing
behaviour): hooks, life, entry office, words, absent, config's office rows,
health's office-plugin cases, claim-attach's office set. Killers run below.

## Mutants (literal edits; each restored from a pristine copy)

| # | Edit | Test run | Result |
|---|---|---|---|
| 1 | `office_locator.lua`: `local ENTRY_MODULE = 'aineo_office'` → `'aineo.office_plugin'` | `tests/test_office_locator.lua` | killed, assertion (7 cases) |
| 1b | same edit | `tests/test_office_boundary.lua` (aineo) | killed, assertion |
| 2 | aineo-office `lua/aineo_office/pack/init.lua`: add `local lua_pattern = require('aineo.config').lua_pattern_problem` | `tests/test_office_boundary.lua` (aineo-office) | killed, assertion |
| 3 | `entry/office.lua` `transcript_for_session`: `local named = … named_transcripts[tab][session_id]` → `local named = nil` | hooks, narrowed to the transcript group | killed, assertion (2 cases) |
| 3b | same line → `select(2, next(named_transcripts[tab]))` | same group | killed, assertion (not handed for another session) |
| 3c | `transcript_of`: `tab.panes_session() or tab.session_id()` → `tab.session_id()` | same group | killed, assertion (claimed session) |
| 4 | `take_permission_wait`: `(is_of_the_tab or office.follows_session(session_id))` → `is_of_the_tab` | hooks, narrowed to the wait group | killed, assertion |
| 5 | `office_check.lua`: `replaced_pieces = settings.pieces,` → `replaced_pieces = nil,` | words, narrowed to the check group | killed, assertion |

## Suites

- aineo, `make test` on `551d3deb`, Neovim 0.12.5 on the host: 9452 cases,
  `Fails (1)` — `test_entry_claude_name.lua` › "draws Claude Code again on an
  empty title that comes while the editor draws nothing else", which reads
  the working folder in Claude's window title and fails on long checkout
  paths; the file is untouched by this branch and names no office.
- aineo-office, `make test` on `93a570b` with aineo at the pin: 2035 cases,
  `Fails (0)`, exit 0.
- Lint: `stylua --check` and `selene` clean on both repositories.

## Task lines

- **T198** — merged (PR #463 into `dev`, released in aineo `v0.2.125`): the office lives in aineo-office (`aineo_office`), aineo
  finds it through the locator alone; aineo's suite runs without it on a
  stand-in. aineo-office's `AINEO_COMMIT` pins the head of
  `refactor/t198-office-moved`; re-pinned to aineo's `v0.2.125` after the release (see Commits).
- **T197** open items, now: office annotations name office-side types — done;
  office tests build their host through aineo — still true, by design (they
  run with aineo on 'runtimepath'); modularity skill's direction table lacks the
  office rows — open, for the orchestrator (an `ai/` change): the office's
  five planned rows no longer describe aineo; aineo-office is outside aineo's
  table.

## Open threads

- The modularity skill's §1 tables (office homes, `aineo-office` packs) are
  stale for aineo; not touched (not this packet's).
- aineo's root `CLAUDE.md` and the specialists' files may name office homes;
  not touched.
- `test_entry_claude_name.lua` › "draws Claude Code again on an empty title…"
  failed once in this worktree: it reads the working folder in Claude's window
  title, and fails on long checkout paths (a known, path-dependent failure);
  it names no office.
- Closed after the merge: aineo-office is tagged `v0.1.0`.

## Commits
On `dev`, rebased by PR #463:

- `2275740a` move the office to its own repository, github.com/mathiasbrito/aineo-office, and find it through the locator alone
- `69a91e03` license aineo under MIT

Release: aineo `v0.2.125`, `main` `e32d990b` (PR #464).

aineo-office, public at github.com/mathiasbrito/aineo-office, `main` pushed by the user:

- `93a570b` first commit
- `728cbf0` MIT licence (the user chose MIT for both repositories, 2026-12-07)
- `9f5099e` aineo pinned at `v0.2.125`; tagged `v0.1.0`

## After the merge
- `test_entry_terminal_pane` failed once, only while another suite loaded the machine. It passed 3 of 3 and 13 of 13 run alone: a load race, not a regression. This replaces the single failure the Suites section names, which came from a worktree on a long checkout path.
- Open, for the orchestrator on an `ai/` branch in aineo: the modularity skill's direction table needs its office rows updated.
