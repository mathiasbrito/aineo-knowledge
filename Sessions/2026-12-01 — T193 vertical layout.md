---
date: 2026-12-01
author: Mathias Santos de Brito, with Claude (implementer agent)
branch: feature/t193-vertical-layout
tags: [session, aineo, layout, T193]
---

# 2026-12-01 — T193: a vertical layout for portrait screens

**Author:** Mathias Santos de Brito, with Claude (implementer agent)
**Branch:** `feature/t193-vertical-layout`, off `origin/dev` at `41f45a24`

## Links

- [[Projects/aineo]]
- Wave 21 (prompt-driven, D30); the orchestrator's T193 brief
- [[Planning/aineo — v1 agent console]] (D29, D30; C1, C2)

## What was asked

The user, verbatim: "I need a layout for screens in the vertical..."; after
the orchestrator's proposal of stacked bands: "claude in the bottom or in the
top if mirrored, explorer must be in the vertical as you proposed...".

## What was done

- **Layout, vertical.** On `orientation = 'vertical'` (or `'auto'` with
  `columns < 2 * lines`) the layout stacks full-width bands: the panes band
  (panes column with the explorer column beside it, on its side, as tall as
  the band), the file band between while a file or diff is open, Claude's
  band. Heights: half/half without a file; 25/35/40 with one; kept on
  `VimResized`. Claude's band is at the bottom for `claude_side = 'left'`
  (the default side) and at the top for `'right'`; swap and mirror reuse
  `set_claude_side()` / `set_column_sides()` unchanged.
- **Two thin modules** in the layout home: `aineo.layout.orientation` (auto
  rule, `CELL_HEIGHT_IN_WIDTHS = 2`, the edge Claude and the panes go to) and
  `aineo.layout.bands` (reading the stack, the shares, the placing pass, the
  in-place check, sizing in order). `columns.lua` gained `stacked_nodes()` and
  `windows_of_row_around()`.
- **`set_orientation()`** and `arrangement.orientation`; a switch moves
  windows as a swap does, ends a zoom, then gives Claude's terminal a fresh
  size. Under `'auto'`, a `VimResized` that crosses the line re-lays the
  shown tab and lays out hidden tabs at once (sized on `TabEnter`).
- **Zoom:** `zoom.lua`'s `take_rows()` now shrinks the windows above the
  zoomed one first and then takes exactly the spare rows below, so rows
  stay in the panes column even when it shares its frame with the file band
  (vertical, no explorer). Band sizing and the zoom run with `'winfixheight'`
  lifted in vertical: measured in a child Neovim, with it set Neovim takes a
  window's rows from the next unpinned window — the file band — not its
  neighbour.
- **Entry:** `layout.orientation` (default `'auto'`) in the kernel;
  `aineo.entry.layout_orientation` keeps the choice for the editor's life;
  `:Aineo layout vertical|horizontal|auto` with `<Plug>` mappings and
  completion via `SUBCOMMAND_WORDS`.
- **Refactor forced by LuaJIT:** `make_layout()` hit the 200-local limit;
  its fifteen constants moved to module scope unchanged.
- **Docs:** `*aineo-layout-vertical*` with the agreed drawings, the setting,
  commands, `<Plug>` mappings, swap/mirror on bands, zoom and file focus;
  README paragraph and drawing.

## Decisions and why

- The layout's own default orientation is `'horizontal'` (no arrangement
  field = today's behaviour), the config default `'auto'`: layout suites run
  unchanged; entry suites run at 240×42, which `'auto'` keeps horizontal.
- `place_bands()` moves the explorer to the panes edge across the whole width
  and then splits the panes column into it — the only way found to give the
  explorer the height of the whole panes column rather than one window's.
- In vertical a full-width window showing a file or a diff is the file band's,
  not "a window across the screen", so placing never moves it to an edge.
- File focus in vertical: the panes column closes, the file band takes its
  rows, Claude keeps its height; the explorer column, when on, is left as a
  full-width band of its own until the focus ends (not in the brief; flagged).

## Arrived green, and why

Tests that passed on first run, each with its killer (all run, all assertion
kills unless noted): the file band's three cases and the explorer toggle
(edges and band sizing written in units 1–2; M4, M6, M7, M9); swap back to
the bottom (M8); mirror keeps windows and cursor (cursor: M22); auto's
"columns again", "leaves horizontal", "leaves vertical" (M1, M2); zoom full
and resize (green by nature of `full_zoom.restore` and `keep_proportions`);
open() validation (M23);
reopen beside the explorer (M10); file focus without an explorer (green by
nature: Neovim gives the closed windows' rows to the file band); run pane
(M9); entry "the setting … horizontal" (M19).

## Mutants

Each run alone from a pristine copy against a narrowed copy of its group
(baselines all green); kills are assertion failures.

| # | literal edit | file | result |
|---|---|---|---|
| M1 | `return 'vertical'` → `return 'horizontal'` in `resolve()` | orientation.lua | killed (3) |
| M2 | drop `lay_out_in(wanted_orientation())` from `keep_proportions()` | init.lua | killed (2) |
| M3 | drop it from the hidden-tab branch of `keep_proportions_of_the_tab_shown()` | init.lua | killed (1) |
| M4 | `{ split = right_column_edge(), win = claude }` → `{ split = 'right', … }` in `open_file_column()` | init.lua | killed (2) |
| M5 | drop `state.explorer_column = explorer_side` in `move_columns_to()` | init.lua | killed (1) |
| M6 | `FILE_SHARE = 0.35` → `0.5` | bands.lua | killed (1) |
| M7 | `if not has_file_band then` → `if false then` | bands.lua | killed (1) |
| M8 | `claude_edge()` vertical → always `'below'` | orientation.lua | killed (1) |
| M9 | explorer split `side.opposite(plan.explorer_side)` → `plan.explorer_side` | bands.lua | killed (2) |
| M10 | `has_explorer_beside()` → `return true or …` | bands.lua | killed (1) |
| M11 | `for index = 1, position - 1` → `for index = 1, 0` in `take_rows()` | zoom.lua | killed (1) |
| M12 | `sizing_in_order()`: `if is_vertical()` → `if false` | init.lua | killed (4) |
| M13 | drop `#panes > 0 and` in `keep_explorer_outermost()` | init.lua | killed (1) |
| M14 | add `nvim_set_current_win(claude)` after `place_bands()` in `move_columns_to()` | init.lua | equivalent: inside `nvim_win_call()`, which restores the current window; survived the whole file |
| M15 | vertical edge choice in `open_explorer_column()` → `state.explorer_column` | init.lua | survived → code removed |
| M16 | drop the file/diff exclusion in `windows_across_the_screen()` | init.lua | killed (1) |
| M17 | drop `lay_out_in()` from `open()`'s restore branch | init.lua | killed (1) |
| M18 | `is_orientation` → `return true` | config/init.lua | killed (6) |
| M19 | `orientation = layout_orientation.current(config)` → `'auto'` | entry/tab.lua | killed (2) |
| M20 | drop `set_orientation()` from the action loop | entry/actions.lua | killed (2) |
| M21 | drop `or is_vertical()` from `size_focused_columns()` | init.lua | survived → guard removed |
| M22 | `nvim_set_current_win(claude)` after `lay_out_in()`'s win call | init.lua | killed (1) |
| M23 | `arrangement.orientation`'s validator → `function() return true end` | init.lua | killed (1) |

The brief's three: auto never switching (M1, M2, M3), the file band beside
instead of between (M4), mirror not moving the explorer (M5) — killed.

## Test runs on the final tree

Every `tests/test_layout*.lua` file (38, the new one included) and
`test_entry_layout_vertical`, `_mirror`, `_side`, `_default`, `test_config`,
`test_entry`, `test_doc`, `test_entry_zoom`, `test_entry_explorer_column`,
`test_entry_file_beside_explorer`, `test_entry_full_zoom`: 46 files, `Fails (0)`
each. `make lint` clean.

## Open threads

- Whole suite not run by the implementer (D30); the orchestrator runs it at
  verification, as the brief says (this reaches the layout core).
- `windows_across_the_screen()` in vertical treats a full-width help or
  quickfix window between the bands as across; with Claude's window closed a
  quickfix at the bottom is read as file band only if it shows a file.
- A window the user splits off the panes column by hand, without the
  explorer column, reads as file band in vertical.
- File focus in vertical with the explorer on: the explorer is a full-width
  band while the focus is applied.
- Swap and mirror appear in no cheatsheet or keys table (no default key), so
  the new commands join them only in the `<Plug>` list.

## Task lines

- **T193** — done on `feature/t193-vertical-layout`, merged 2026-12-02 (PR #454
  into `dev`), released in `v0.2.121` (PR #455, `main` `449e725c`): vertical layout (bands), `layout.orientation`
  (`'auto'` default), `:Aineo layout vertical|horizontal|auto` with
  `<Plug>` mappings; docs `*aineo-layout-vertical*`. Open: file focus with
  the explorer column in vertical (explorer band full width).

## Commits

On `dev`, rebased by PR #454:

- `0bd53b76` Lay the layout out in bands on a screen taller than wide
- `f10f4528` Add layout.orientation and :Aineo layout vertical, horizontal, auto
- `471cacc2` Drop vertical-layout code no test needs
- `362abd94` Pin the vertical layout's <Plug> mappings and doc tags (the orchestrator's verification found `tests/test_plugin.lua`'s pinned list missing the new mappings)

Release: `v0.2.121`, `main` `449e725c` (PR #455).
