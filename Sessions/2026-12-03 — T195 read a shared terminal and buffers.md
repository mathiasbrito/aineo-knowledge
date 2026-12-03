---
tags: [session, aineo, T195]
---

# 2026-12-03 — T195 Read a shared terminal and the editor's buffers

**Author:** Mathias Santos de Brito, with Claude (implementer agent)
**Branch:** `feature/t195-read-terminal-and-buffers` (off `dev` at `362abd94`)
**Wave:** 21, prompt-driven; a regular packet (D26: whole suite before hand-back)

## Links

- [[Projects/aineo]]
- [[Planning/aineo — v1 agent console]] — D85, D87 (the run tools `terminal_output` reuses), C5 (the report server), C16 (the run pane)
- The packet's brief (wave 21, T195), with the user's words and the orchestrator's agreed proposal

## The user's words

"I want a way to let the agent look at the terminal buffer when I open the terminal with \pt maybe as a stream while I operate so that it can go captureing the output and act when I ask, or by reading an amount of lines that I instruct to. I imagine that this is an MCP operation, the same we could have to other buffers, like files, etc." After the orchestrator's proposal: "ok, go ahead".

## What was done

Three read-only MCP tools on aineo's report server, and the sharing of a shell terminal that gates the first.

- **Sharing** (`lua/aineo/entry/shared_terminals.lua`): `S` in Normal mode in the shell of the terminal pane (`\pt`) or in an interactive shell of the run pane (`\X`) shares it with Claude; `S` again stops. `:Aineo terminal share` / `:Aineo terminal unshare` act on the current buffer, with `<Plug>(aineo-terminal-share)`, `<Plug>(aineo-terminal-unshare)` and `<Plug>(aineo-terminal-share-toggle)` (the one `S` is mapped to, buffer-locally). Any other buffer, Claude Code's own terminal included, is refused with a warning. The sharing is a buffer variable: it lasts the buffer's life, a new shell starts unshared, nothing is persisted. Badge: `shared with Claude` as the terminal pane window's window-local winbar, and ` — shared with Claude` after the run pane's title, inside a `%( %)` group.
- **`terminal_output`** {terminal?, pattern?, ignore_case?, last?, after_line?}: reads a shared shell terminal of the calling tab (start-token routing, as the run tools), named `terminal`, `shell`, `shell-2`…; with run_output's filtering (`aineo.run`'s new `read_lines()`, a wrapper of `aineo.run.output`'s `select()`) and words (`aineo.entry.run_tools`' `describe_output()`, now exported, with its line formatting split into `numbered_lines()` and `selection_lines()`). None shared, several shared, an unknown name and an unshared terminal are refused with nothing read; the words tell how the user shares one.
- **`buffers`**: the listed buffers plus help and quickfix buffers a window shows; `aineo://` buffers left out, except a shared terminal of the tab; number, kind (`file`, `terminal`, `scratch`, `help`, `quickfix`), name, unsaved edits, shared or not for a terminal.
- **`buffer_read`** {number? | name?, from?, to? | pattern?, ignore_case?, last?, after_line?}: the buffer as it is now, unsaved edits included; at most 400 lines and 32768 bytes (`aineo.mcp`'s `buffer_read_limits()`), cut between characters, and the answer says where it was cut. An unshared terminal is refused, pointing to `terminal_output`; a listed but unloaded buffer is refused rather than read as empty; a terminal's padding rows are left out, as `terminal_output` leaves them.
- **Server side** (`lua/aineo/mcp/read_tools.lua`): the three tools listed right after the run tools, each `annotations.readOnlyHint = true`, no every-call `_meta`; pre-allowed in `--allowedTools`. Their arguments are checked by `aineo.mcp.run_tools`' field checker, exported as `validate_fields()`; `terminal_output`'s description reuses run_output's regex, rows and time-bound sentences, exported from `run_tools`.
- **`mcp.read_buffers`** (default `true`): `false` makes `mcp_servers()` tell the relay `AINEO_READ_BUFFERS=0`, so `tools/list` omits `buffers` and `buffer_read` and a call of them is an unknown tool; they leave `--allowedTools` and the instructions; and the editor refuses them at call time, reading the setting each call.
- **Instructions**: the run paragraph's "The interactive shell of the run pane is not read." now says `run_output` does not read those shells and `terminal_output` reads them once shared; a new read paragraph tells the agent to read a terminal only once the user shared it, to ask the user to share one rather than guess, to follow with `after_line`, and to keep buffer reads small.
- **Docs**: `doc/aineo.txt` — `*aineo-terminal-share*` (the boundary stated plainly), `*:Aineo-terminal*`, the three `<Plug>` entries, `*aineo-config-mcp.read_buffers*`, cross-references from the panes, run and run-tools sections; README's terminal-pane keys, MCP tools and settings.

## Decisions (orchestrator-level, for the record)

- `S` is the key: unmapped in a terminal buffer's Normal mode (Vim's `S` is a change, refused there with E21) and no aineo buffer-local key uses it in these buffers. No clash.
- The toggle has a `<Plug>` of its own and no `:Aineo` word; `:Aineo terminal` takes `share` and `unshare` only, as the brief names.
- Terminal names: `terminal` for the terminal pane's shell, `shell`, `shell-2`… for the run pane's interactive shells, oldest first (they renumber when an older one leaves).
- The read tools ride the run tools' channel (`deliverers.run_call`, `receive_run_call()`, `take_run_call()`), which dispatches read tools to `aineo.entry.read_tools`; no new RPC entry point in the editor.
- The read tools are listed right after the run tools rather than last: appending them moved the tools the walkthrough and test-layout suites find by their place from the end.
- A `BufWinEnter` handler that redrew the badge was removed: its mutant survived every flow, because Neovim restores a buffer's window-local `winbar` in any window that shows it later.
- `%{}` drops the spaces its result begins with when it follows another item (measured, Neovim 0.12.5), so the run pane's separator lives in a `%( %)` group that Neovim empties with the badge.

## Arrived green, and why

See the PR body's table: tests pinning code written in the same step as an earlier unit (delivery, options checks, the key's toggle and commands, the listing's branches) or spent by the reused selection (`after_line`, `pattern`, the second read). Each has a named mutant, run.

## Mutants

| Mutant (literal edit in the scratch runner) | File | Result |
|---|---|---|
| MB1 unshared terminal read | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| MB1b every terminal taken as shared | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 4, assertion failures 4) |
| MB2 after_line ignored | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 3, assertion failures 3) |
| MB3 aineo:// listed | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| MB4 cap ignored | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 4, assertion failures 4) |
| MB5 read_buffers=false still lists | `lua/aineo/mcp/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M6 is_read_tool ignores options | `lua/aineo/mcp/read_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M7 read call not delivered | `lua/aineo/mcp/protocol.lua` | killed by assertion (Fails 4, assertion failures 4) |
| M8 env set when on | `lua/aineo/mcp/init.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M9 not read-only | `lua/aineo/mcp/read_tools.lua` | killed by assertion (Fails 3, assertion failures 3) |
| M10 number and name both taken | `lua/aineo/mcp/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M11 range with a filter taken | `lua/aineo/mcp/read_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M12 to before from taken | `lua/aineo/mcp/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M13 editor ignores read_buffers | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M14 editors.lua reads no setting | `lua/aineo/entry/editors.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M15 S never unshares | `lua/aineo/entry/shared_terminals.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M16 badge kept on unshare | `lua/aineo/entry/shared_terminals.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M17 badge set for the window, not the buffer | `lua/aineo/entry/shared_terminals.lua` | survived — equivalent on Neovim 0.12.5: `vim.wo[w].winbar` sets no global value, a new buffer in that window gets `''` (measured with `nvim --clean`) (Fails 0, assertion failures 0) |
| M18 run winbar without badge | `lua/aineo/entry/tab.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M19 shared terminals looked up editor-wide | `lua/aineo/entry/shared_terminals.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M20 name picks the first shared | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M21 several shared read the first | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M22 unknown name lists all as shared | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M23 buffer_read reads an unshared terminal | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M24 unloaded buffer read as empty | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M25 cut inside a character | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M26 filters ignored | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 6, assertion failures 6) |
| M27 terminal padding read | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M28 relative name not resolved | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M29 help and quickfix in a window left out | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M30 shared terminal not listed | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M31 unsaved edits not flagged | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M32 :Aineo terminal share unshares | `lua/aineo/entry/actions.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M33 no warning outside a shell | `lua/aineo/entry/shared_terminals.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M34 allowed tools lack the read tools | `lua/aineo/mcp/init.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M35 instructions keep the buffer tools when off | `lua/aineo/mcp/init.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M36 tab passes read_buffers on | `lua/aineo/entry/tab.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M37 setting off by default | `lua/aineo/config/init.lua` | killed by assertion (Fails 6, assertion failures 6) |
| M38 relay ignores its environment | `lua/aineo/mcp/relay.lua` | killed by assertion (Fails 3, assertion failures 3) |
| M40 pattern ignored | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 5, assertion failures 5) |
| M41 terminal regex failure read as nothing | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M44 buffer regex failure read as nothing | `lua/aineo/entry/buffer_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| MB1e unshared terminal read, end to end | `lua/aineo/entry/read_tools.lua` | killed by assertion (Fails 1, assertion failures 1) |
| M42 read tools listed last | `lua/aineo/mcp/protocol.lua` | killed by assertion (Fails 2, assertion failures 2) |
| M39 run-pane shells get no S | `lua/aineo/entry/run_pane.lua` | killed by assertion after the `S is mapped` case (in the first run it failed only by E21) (Fails 2, assertion failures 1) |
| M43 pane shell gets no S | `lua/aineo/entry/tab.lua` | killed by assertion after the `S is mapped` case (in the first run it failed only by E21) (Fails 7, assertion failures 1) |

Each mutant ran against its whole target test file on the final tree (`3e478c1b` for M39/M43, `02fcc75e` for the others, whose code and target tests are unchanged since). Brief's five: MB1/MB1b/MB1e, MB2, MB3, MB4, MB5/M38 — all killed by assertion.

## Suite

Whole suite at `3e478c1b` (Neovim 0.12.5, host): 11355 cases, `Fails (2)`: `test_entry_claude_name.lua` fails alone at the base `362abd94` too (long checkout path, known); `test_entry_run_follow.lua` passes alone.

## Open threads

- Tests reach `aineo.entry.read_tools` and `aineo.entry.shared_terminals` directly, as `tests/test_entry_run_tools.lua` reaches `aineo.entry.run_tools`: the deep-require check prints those lines.
- A `buffer_read` range past the buffer's end answers `(no matching lines)` rather than naming the range.
- `buffers` gives the full `term://` name of a terminal; long, but exact.
- OSC 133 prompt marks (reading by command) left out, as agreed.

## Task lines

- **T195** — *done*, merged 2026-12-03 (PR #457 into `dev`), released in `v0.2.122` (PR #458, `main` `8d759f9f`): `terminal_output`, `buffers` and `buffer_read` on aineo's MCP server (C5; reuses D85/D87's `run_output` filtering); sharing per shell terminal by `S` / `:Aineo terminal share|unshare`, off by default, badge in the winbar; `mcp.read_buffers` (default true) turns the buffer tools off. Branch `feature/t195-read-terminal-and-buffers`, commits recorded after the merge.

## Commits

On `dev`, rebased by PR #457:

- `85d4a2d5` Serve terminal_output, buffers and buffer_read on the report server
- `cb9573ae` Let the user share a shell terminal with Claude, and read it and buffers
- `45c017b4` Pin the by-name terminal read and the badge's buffer-local winbar
- `2fb6bf21` Pin that S is mapped in both kinds of shell terminal and nowhere else

Release: `v0.2.122`, `main` `8d759f9f` (PR #458, with T194). The orchestrator's whole-suite verification on the branch's tree: Fails (0).
