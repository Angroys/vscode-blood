# Design

## Parts

Each folder is a namespace. A part may use only those above it in this table.

| Folder | What it does | Main interface |
| --- | --- | --- |
| `base` | JSON with comments, property lists, small helpers | `parse_jsonc`, `text_at` |
| `model` | The text: a piece tree, undo, encodings, line breaks | `Document`, `Tree`, `Sel` |
| `lang` | Language configurations: comments, brackets, indentation | `Config` |
| `editor` | Everything that edits or moves in one text, with many cursors | `Editor`, `Finder`, `folds`, `matching` |
| `textmate` | Grammars and themes: text in, coloured tokens out | `Engine.tokenize`, `Engine.style_of` |
| `ext` | Reads what extensions describe in `package.json` | `load_folder` |
| `platform` | Settings, key bindings, `when` clauses, globs, `.gitignore` | `Settings`, `Keymap`, `Context` |
| `paint` | A list of things to draw, and how wide text is | `List`, `Metrics` |
| `terminal` | Programs in pseudo-terminals, and what they show | `Shell`, `Term` |
| `workbench` | The whole window as plain data: tabs, explorer, search, palette, dialogs | `App.key`, `App.mouse_down`, `App.run`, `App.draw` |
| `mac` | AppKit, CoreText and CoreGraphics | `Window`, `Canvas` |

`main.blood` reads the command line. `smoke.blood` drives the finished program.

## Why it is built this way

- **`workbench` does not know AppKit.** Keys and clicks go in, a list of rectangles and texts comes
  out. So nearly everything can be tested without a window, and another system needs only a
  replacement for `mac`.
- **One view, drawn by us.** A window full of `NSTextView`s would use more memory and could not
  behave like VS Code's editor. CoreText draws the glyphs into one bitmap, which the window shows.
  AppKit is used for the window, menu bar, panels, clipboard and events.
- **Drawing notes what can be clicked.** `App.zones` is filled while painting, so what is visible
  and what reacts to the mouse cannot differ.
- **No threads.** Colouring, listing files and searching are done in small steps between events.
  The program sleeps when there is nothing to do.
- **Unsaved text is kept by the program itself.** `App.step_backups` runs between events and writes
  changed texts to `Backups/w1`, `w2` and so on, one folder for every running copy, held by a file
  lock that the system drops when the program ends in any way. A text is written to a new file that
  then replaces the old copy, and the copy goes only when the text was saved or given up.
- **Rows and lines.** With word wrap, `Tab.wraps` knows how many rows every line takes and follows
  `Document.changes`, so an edit looks only at the lines it touched. `model.Sel.before` tells the end
  of a row from the start of the next one.
- **Requests.** What needs the system (panels, Trash, quitting) is put into `App.requests` and done
  by `mac`, so tests can look at it instead.
- **VS Code's own data.** Grammars, themes, language configurations and default settings are the
  original files. Its tests for the piece tree, words, lines, comments and folding are translated.

- **The panel** (`workbench/panel.blood`) is one area below the editors. `App.panel_rect` says where,
  and `App.layout` gives the editors the rest. A second view in it, such as problems, needs an entry
  beside the title and a branch in `draw_panel`.
- **Terminals.** Commands only note what should happen. `App.step_terminals` starts, writes, reads,
  resizes and ends without ever waiting, and `mac` calls it between events. The output of a program
  wakes the loop through a `CFFileDescriptor`, so an idle terminal costs nothing. `terminal/shell`
  holds the process, `terminal/term` adds the emulator. Both use packages that come with Blood: `vt`,
  all in Blood, and `pty`, which has a small C file for starting a process in a pseudo-terminal.
  A `pty.Pty` must be used up exactly once, which a plain struct cannot promise; it lives in a box of
  `std.hot`, and `Shell.close` empties that.
- **Ending.** Everything in a terminal belongs to one session. Closing sends a hang-up, waits half a
  second, and then kills every process of the session, found with `proc_listpids` and `getsid`.

## Work packages

These can be done at the same time, because each adds a new namespace and only a few lines to
`workbench`. Do first the ones at the top.

| Package | Contains | Touches |
| --- | --- | --- |
| A. Text input | Done: input methods, dead keys. Open: blinking cursor, drag and drop, context menus | `mac` |
| B. Editor view | Done: word wrap. Open: minimap, sticky scroll, bracket colours, whitespace, rulers | `workbench/draw`, `view` |
| C. Panel and terminal | Done: the panel, terminals. Open: find, shell integration, tasks, problem matchers | `terminal`, new `tasks` |
| D. Source control | Line and word diff, gutter marks, diff editor, `git` as a process, blame, merge conflicts | new `diff`, `git` |
| E. Language servers | JSON-RPC, completion, hover, signatures, definitions, rename, problems | new `lsp` |
| F. Debugger | DAP client, breakpoints, variables, call stack, console | new `dap`, after C |
| G. Snippets and Emmet | Snippet syntax, tab stops, completion list | `editor`, shares the list with E |
| H. Settings pages | Settings and key binding editors, profiles | `workbench` |
| I. Extensions | Open VSX, `.vsix` files, then the experiment in EXTENSIONS.md | `ext`, new `host` |
| J. GitHub | Sign-in with a client id from the settings, pull requests, issues; tested against a local server | after D |
| K. Accessibility | VoiceOver through `NSAccessibility`, high contrast | `mac` |
| L. Remote and notebooks | SSH, containers, notebooks | last |

Rules for all: the folder always compiles; a row in FEATURES.md becomes "works" only with a test
that ran; nothing may write outside its own user folder and the opened folder.

## Risks

- **Extensions** decide whether this can replace VS Code, and most need JavaScript.
  See EXTENSIONS.md.
- **Size.** VS Code has more than a million lines and changes every month. This port follows
  version 1.152.0 and will always be behind.
- **Accessibility.** Drawing everything ourselves means VoiceOver sees nothing until package K.
- **Blood is pre-alpha.** Its language and library change; `package.lock` and the README name the
  version used.
- **Colouring speed.** About 25 to 40 microseconds a line. Jumping far into a long file shows
  plain text for a moment.
