---
date: 2026-12-02
author: Mathias Santos de Brito, with Claude (implementer agent)
branch: bugfix/t194-buf-modified-set
tags: [session, aineo, explorer, T194]
---

# 2026-12-02 — T194: the layout opens on a Neovim without BufModifiedSet

- **author:** Mathias Santos de Brito, with Claude (implementer agent)
- **branch:** `bugfix/t194-buf-modified-set` (off dev at 362abd94)

## What was done

The explorer's `watch_editor` registered `BufModifiedSet` unconditionally; Neovim 0.13-dev removed the event, so the layout failed to open with `open-failed`. The events are now chosen once by `lua/aineo/explorer/editor_events.lua` (`watches(event_exists)`), driven by `vim.fn.exists('##BufModifiedSet')`. Where the event exists the autocommand is unchanged; where it does not, `OptionSet` (pattern `modified`) and a second autocommand for `TextChanged`, `TextChangedI`, `BufWritePost`, `DiagnosticChanged` take its place.

## Findings

- On 0.12.5, `BufModifiedSet` and `TextChanged` do not fire for keys fed with `nvim_feedkeys(..., 'x')` in the suite's own Neovim (no main-loop pass); the integration test therefore drives a child Neovim with `child.type_keys`. `OptionSet` for `modified` does fire for `vim.bo.modified = …`.
- An `OptionSet` pattern filters every event of the same autocommand, so the pattern needs its own autocommand.
- Event audit of `lua/` and `plugin/`: no other removed event name is registered (`BufModifiedSet` only).
- The removal itself could not be reproduced on 0.12.5; the test stubs `vim.fn.exists`.

## Task lines

- [x] T194 (merged 2026-12-03, PR #456 into `dev`; released in `v0.2.122`, PR #458, `main` `8d759f9f`) — the explorer follows the editor without `BufModifiedSet`: events chosen by `editor_events.watches`, tests `test_explorer_editor_events.lua` and `test_explorer_home_unsaved_follow.lua`, mutant (unconditional `BufModifiedSet`) killed.
- [x] Verified by the orchestrator on a Neovim 0.13.0-dev host before the merge: the layout opened (`vim.g.aineo_startup.reason == "opened"`, `BufModifiedSet` absent) and the explorer's unsaved mark went from 0 to 1 after an edit.

## Commits

On `dev`, rebased by PR #456:

- `eaca8551` Follow the editor's unsaved edits without BufModifiedSet

Release: `v0.2.122`, `main` `8d759f9f` (PR #458, with T195).
