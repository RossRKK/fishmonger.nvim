# fishmonger.nvim

> It's where I go for my fish. 🐟

A tmux-style tab manager for a single side terminal in Neovim. One side window
hosts many shells as numbered tabs: they stay alive but hidden when you switch
away (the tmux-pane model), with a `<C-b>` prefix, `move-window` semantics, and
a tab strip rendered in the tabline. No tmux backend — the window semantics are
reimplemented natively over nvim terminal buffers, spawned directly with
`jobstart`.

## Requirements

- Neovim 0.10+

## Install

[lazy.nvim][]:

```lua
{
  "RossRKK/fishmonger.nvim",
  config = function()
    require("fishmonger").setup()
    require("fishmonger").setup_keymaps() -- <C-b>{1-9} tab keys, etc.
    require("fishmonger").setup_exit()
  end,
}
```

## Agent view

Terminals running a coding agent can report what the agent is *doing* —
crucially, whether it has finished or is **blocked on you**, which nothing in the
terminal's byte stream distinguishes. `<C-b>A` opens a list of every agent across
every tabpage, blocked ones first, one key per row to jump to it (switch tabpage
and surface its terminal). `fishmonger.view.items()` returns the same rows as
data for embedding elsewhere — a dashboard, a statusline.

`<C-b>a` starts a new agent in the current tabpage: fishmonger doesn't know
what an agent is, so it calls `setup({ new_agent = fn(tab) })`, which might
host a chat as a new tab (see Hosted buffers). Without one, `<C-b>a` is
unbound.

It's fed by the agent writing a small JSON file per session into
`$XDG_RUNTIME_DIR/claude-agents`, which `fishmonger.agent` watches:

```json
{ "session": "…", "state": "permission", "detail": "needs Bash",
  "cwd": "/path", "agent_pid": 1234, "pids": [1234, 99, 1],
  "transcript": "/path/to/session.jsonl" }
```

`state` is one of `busy`, `permission`, `asking`, `plan`, `asked`, `idle`,
`done`. `pids` is the writer's process-ancestor chain: a session belongs to the
terminal whose shell pid appears in it, which stays exact with several agents in
one directory. `agent_pid` is checked against `/proc`, so a killed agent's file
is reaped rather than showing as blocked forever.

Read and unread are yours, kept in nvim rather than in the file: `<C-b>r` shows
the current terminal's agent as read (an empty circle) and `<C-b>u` as unread
(a question mark), whatever its state, until the agent writes its next status.
Entering terminal mode in a finished agent's terminal marks it read.

For Claude Code, an `agent-status` hook script writes those files from
`UserPromptSubmit` / `PreToolUse` / `Notification` / `Stop` / `SessionEnd`. Any
agent that writes the same shape works.

## Referenced files

`<C-b>f` opens a list under the terminal of the files its agent's session has
read, edited or pointed at, most recent first and each once: file inputs of
tool calls (`Read`, `Edit`, `Write`, `NotebookEdit`) and `path[:line]`
references in its replies, read from the end of the session's Claude Code
transcript. Relative paths are taken from the session's `cwd`; only files that
exist are listed, with the line their latest reference gave. `<CR>` opens one
(`setup({ open_file = fn(path, line) })` routes it, else the widest window
outside the panel), `q` or `<C-b>f` again closes the list. It follows the
terminal window's tab and re-reads when the transcript has changed.

## Tours

An agent leads you through files in order with
`require("fishmonger.tour").show({ id, session, title, steps, report })`, each
step `{ path, line?, description }`, over RPC (`nvim --server $NVIM
--remote-expr`). The tour belongs to its session: its steps dock as a list
under whichever terminal shows that session, and its first step opens as soon
as that terminal is in view, focus staying put, unless you are editing a file
then, when it waits for `<CR>`. Above the list, a read-only
`markdown` buffer shows the note of the step under the list's cursor (which
moves to each step as it opens), for whatever renders markdown to draw;
`<C-b>n` hides or shows it. `<CR>` opens the step under the cursor, `q` in
the list or the note dismisses the tour. Each move writes `{ id, status, current?,
visited }` (`status` is `active` or `dismissed`) to the `report` file, for the
agent to read; `finish({ session })` ends the tour from the agent's side.
`show` returns `""`, or why it refused (no steps, or no terminal here runs the
session).

`jump({ session, path, line?, col? })` takes you to one place for an agent: at
once if its terminal is in view and you aren't editing, else as a `↪` row after
its tour's steps (or alone) that `<CR>` opens. It returns `"opened"`,
`"waiting"`, or why neither. Waiting jumps outlast the tour's `finish`; `q` drops
them with it.

## Hosted buffers

A tab can hold any buffer, not only a terminal: `show(slot, { buf = bufnr })`
puts that buffer in an empty slot (an agent's chat buffer, a log). It switches,
moves, transfers and docks like a terminal, and its tab is named after the
buffer's file. `send` appends to its last line and types on from there. `<C-b>&`
deletes the buffer; deleting it any other way frees the slot too. It keeps its
own filetype, so a layout manager that docks by filetype needs it listed.

A hosted tab can build windows of its own around its buffer, as a chat lays out
its prompt under the messages: `show(slot, { buf = bufnr, on_show = fn(win),
on_hide = fn() })`. `on_show` runs each time the buffer is shown, with the
window it is in. `on_hide` runs before the buffer leaves that window: another
tab takes it, the panel closes, the tab is killed or moves to another tabpage.
`windows = fn() -> win[]` names the windows `on_show` built: they are never the
editor area `<C-b>Z` moves a tab into, and `<C-b>` pressed in one acts on its tab.
`send = fn(text)` types what `send` is given into a prompt of its own, once the
tab is shown, in place of appending to the buffer's last line.
`dir(tab)` is the directory such a tab should start in: the tabpage's own cwd,
whichever of its windows has focus.

A hosted tab running an agent has no shell for its session to be matched to, so
it names the session itself: `show(slot, { buf = bufnr, session = fn() -> id?,
title = fn() -> string? })`. `session` returns the id the agent's status file
carries, and the tab, the agent view and `tabs()` then show that session's
status and colour as they do a terminal's. `title` names the tab in place of
the buffer's file.

## API

| Function                       | Description                                         |
| ------------------------------ | --------------------------------------------------- |
| `setup(opts?)`                 | Initialise slot state and the side window. `opts.shell` overrides the shell command spawned in each terminal (default: `vim.o.shell`); `opts.agent` configures agent-status tracking (`{ dir, enabled }`); `opts.project_name(tab)` names a tabpage in the agent view; `opts.workspace(n)` resolves `<C-b>mN`'s workspace number to a tabpage; `opts.open_file(path, line, col)` opens a file from the referenced-files list or a tour; `opts.new_agent(tab)` is what `<C-b>a` does (see Agent view). |
| `setup_keymaps()`              | Register the `<C-b>` prefix tab keymaps.            |
| `setup_exit()`                 | Wire terminal-exit cleanup.                          |
| `show(slot, opts?)`            | Reveal/create the terminal in `slot` in the target window: the current terminal window, else the one used last, else the side panel. A tab already showing in another window swaps places with it. `opts.insert` controls whether focus enters insert mode; `opts.shell` starts a terminal the call creates with that command instead of the configured shell; `opts.buf` fills an empty slot with that buffer instead, with `opts.on_show(win)` / `opts.on_hide()`, `opts.windows()`, `opts.session()` and `opts.title()` (see Hosted buffers). |
| `here()`                       | `<C-b>t`: a terminal in the current window, like `:edit` (`<C-o>` goes back), showing the most recent tab not on screen. |
| `cycle()`                      | `<C-b>o`: focus the next terminal window. |
| `split(direction)`             | `<C-b>"` (`"below"`) / `<C-b>%` (`"right"`): tmux split-window. Split the target terminal window and start a new shell in the lowest free slot. A pane split from the side panel carries `w:fishmonger_side` too. |
| `kill_pane()`                  | `<C-b>x`: tmux kill-pane. Shut down the target terminal's shell and close its window (`<C-b>&` keeps the window, showing another tab). |
| `select(direction)`            | `<C-b>` arrow: tmux select-pane. `wincmd h/j/k/l`, for when the terminal program keeps the ctrl keys. |
| `zoom()`                       | `<C-b>z`: tmux zoom. The side terminal fills the screen and keeps its tab strip, and tab keys still switch inside it. Press again, or enter another split, to dock it. |
| `maximise()`                   | `<C-b>Z`: the side terminal moves into the main window (the widest one outside the panel) and the panel closes: a real layout change, so a file tree beside it stays usable. From a terminal in the editor area it docks back into the panel and the window returns to its file. |
| `tabs(tab?)`                   | A tabpage's terminals as `{ slot, title, icon, hl, agent }`. `icon` is the status glyph: the agent's reported state, else the OSC title's leading glyph. |
| `agents()`                     | Every reporting agent across every tabpage, blocked ones first. |
| `focus(entry)`                 | Switch to an `agents()` entry's tabpage and surface its terminal. |
| `slot_of(buf)`                 | The tabpage and slot holding a terminal or hosted buffer, or nil. |
| `mark(kind)`                   | `<C-b>r` (`"read"`) / `<C-b>u` (`"unread"`): mark the current terminal's agent until its next status write. |
| `files()`                      | `<C-b>f`: toggle the referenced-files list under the target terminal. |
| `tour.toggle_note()`           | `<C-b>n`: hide or show the note above every tour's list. |
| `resize(dim, delta)`           | `<C-Right>`/`<C-Left>` (`"width"`, ±2) and `<C-Up>`/`<C-Down>` (`"height"`, ±2) in normal mode inside the side panel: widen its column, or heighten the panel window the cursor is in. Outside the panel the keys keep their builtin meaning. A width chosen this way, or by any other resize (a drag), sticks through screen resizes and `<C-t>` until `reset_width`. |
| `reset_width(tab?)`            | Put a tabpage's panel back to `setup({ width })` (a number, or a function re-read on every screen resize). |
| `panel_open(tab?)`             | Whether a tabpage's side panel is on screen (what `toggle()` would close). |
| `dir(tab?)`                    | The directory a tabpage works in: its tab-local cwd, not the focused window's. |
| `transfer(tab)`                | Carry the current terminal (live process, scrollback and all) into tabpage `tab`'s lowest free slot and follow it. The process's cwd does not change. |
| `transfer_to(n)`               | `<C-b>mN`: `transfer` to workspace N — `setup({ workspace = fn(n) -> tab })`'s numbering, else the Nth tabpage. |
| `transfer_pick()`              | `vim.ui.select` over the other tabpages by project name, then `transfer`. |
| `view.items()` / `view.popup()`| The agent view as data / as a floating chooser. |

See the source for the full slot API (new / move / transfer / toggle / kill).

The side panel and the panes split from it carry `w:fishmonger_side`. A layout manager that docks it
(edgy, say) should filter on that rather than the `fishmonger` filetype, so a
terminal opened in the editor area with `<C-b>t` stays where it is. The lists
docked under a terminal carry it too, with filetypes `fishmonger-tasks` and
`fishmonger-files`, and publish the height they want in `w:fishmonger_tasks_height`
and `w:fishmonger_files_height` for a manager that sizes windows itself.

## Tests

```bash
nix develop -c make test   # or: nix flake check
```

Headless plenary/busted, with nvim and plenary from the flake; covers the slot bookkeeping (which terminal occupies the
panel, which stay hidden, and how renumbering moves them). `vim.fn.jobstart` is
faked so no real pty is needed.

[lazy.nvim]: https://github.com/folke/lazy.nvim
