# vscode-blood: a macOS code editor in Blood modelled on Visual Studio Code

vscode-blood is an independent first-stage macOS code editor written in [Blood](https://github.com/anomalyco/blood) with AppKit and CoreText that aims to behave like Visual Studio Code without Electron, JavaScript, or a web view. It is for macOS users who want a Visual Studio Code-style editor for opening folders, editing, searching, saving files with hot exit backups, and running integrated terminals, and it is not made, endorsed, or supported by Microsoft. This first version is not a full copy yet and has no source control, debugger, language server, or runnable extension code. Everything was tested without a visible window, so window features such as the menu bar, open and save panels, shared clipboard, opening web pages, moving files to the Trash, and dragging the window were never used in a real window; keep a copy of files that matter.

**State: first stage.** You can open a folder, edit, search and save files, and unsaved text comes back
after a crash or a restart. A panel holds terminals. There is no source control, debugger, language server or extension program yet.
[FEATURES.md](FEATURES.md) lists every area with what works and which test shows it,
[DESIGN.md](DESIGN.md) explains the parts, and [EXTENSIONS.md](EXTENSIONS.md) what is possible
with extensions.

Everything was tested without a visible window. The menu bar, the open and save panels, the
clipboard shared with other programs, opening web pages, moving files to the Trash and dragging the window have code
but were never used in a real window. Keep a copy of files that matter.

> **Not a full copy yet.** This first version does part of what Visual Studio Code does. The goal is an exact copy, and the missing parts
> are listed in [FEATURES.md](FEATURES.md).

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

Needs macOS and the Blood compiler (tested with 0.0.23, which is pre-alpha).

```sh
blood pkg fetch
blood build code.main -o vscode-blood
```

`blood pkg fetch` is needed once: it gets `regex`, `fuzzy`, `vt` and `pty`, which belong to Blood.

Keep the folder `resources` beside the program.

## Use

```sh
./vscode-blood                      # an empty window
./vscode-blood ~/project notes.txt  # a folder and a file
./vscode-blood -g main.py:12:5      # a file at a line and character
```

| Option | |
| --- | --- |
| `-g`, `--goto` | Open files at `file:line:character` |
| `--user-data-dir DIR` | Keep settings in `DIR` |
| `--list-extensions` | List the installed extensions |
| `-v`, `--version`, `-h`, `--help` | |
| `--smoke` | Drive the program without a window in a temporary folder |
| `--measure FILE...` | Print how long opening and scrolling takes, without a window |

Other options of `code` are refused with a message.

Without a folder, the program opens what was open the last time. Quitting does not ask about unsaved
changes: copies of them are kept in `~/Library/Application Support/vscode-blood/Backups` and come
back at the next start, as in VS Code. `"files.hotExit": "off"` makes it ask.

Settings and key bindings use VS Code's own formats: `settings.json` and `keybindings.json` in
`~/Library/Application Support/vscode-blood/User`, and `.vscode/settings.json` in a folder.
VS Code's own folder is never read or changed. Settings that have no effect yet are kept but
ignored; FEATURES.md lists the ones that work.

Extensions with themes, grammars, languages or key bindings can be unpacked into
`User/extensions/NAME`. Their programs do not run.

## Terminal

Ctrl+` opens it, Ctrl+Shift+` adds another and Cmd+\ splits it. It starts your login shell, or the
profile in `terminal.integrated.defaultProfile.osx`. Hiding the panel keeps the programs running, as in
VS Code. Closing a terminal or quitting ends everything that runs in it, also programs started with
`nohup`; use a terminal of its own for what should go on.

## Test

```sh
blood test
./vscode-blood --smoke
```

The tests include 227 cases translated from VS Code's own tests, and compare the colours of 109
files in three themes with VS Code's recorded results.

## Measured

On a MacBook with 8 GB of memory, window of 1200 x 800 points at double resolution, not shown:

| | Memory at rest | Open | Slowest of 200 scroll steps |
| --- | --- | --- | --- |
| No file | 29 MB | 0.04 s to the first picture | |
| 1 MB Python file | 33 MB | 24 ms | 8 ms |
| 50 MB Python file | 93 MB | 76 ms | 6 ms |

A terminal takes 200,000 lines of output in about 1.7 s. Printing them raised the memory from 44 to
46 MB in a run that had used most of the program before.

With word wrap on, a 1 MB file opens in 36 ms and an 18 MB file of 130,000 lines in 0.6 s; typing in
either takes 6 ms. Keeping a copy of the 50 MB file takes about 0.1 s, after a pause of 5 seconds.

Memory is the `mem` column of `top`. As in VS Code, files over 20 MB or 300,000 lines have no
colours, which is why the large file scrolls faster. VS Code itself was not measured: a fair
comparison needs both programs on the same Mac with a visible window of the same size, the same
folder, a new profile without extensions, and the sum over all of VS Code's processes. It would
also have to say that VS Code does much more.

## Questions

### Can vscode-blood replace Visual Studio Code right now?

No, vscode-blood is an independent first-stage port built with pre-alpha Blood 0.0.23 and is not a full copy of Visual Studio Code. It has no source control, debugger, language server, or runnable extension programs, and window features like menus, open and save panels, and the shared clipboard have never been tested in a visible window. Keep a copy of files that matter rather than relying on it for daily work.

### Do Visual Studio Code settings and extensions work in vscode-blood?

Settings and key bindings use Visual Studio Code's JSON formats inside a separate vscode-blood directory, so Visual Studio Code's own folder is never read or modified, and unsupported settings are kept but ignored. Extensions with themes, grammars, languages, or key bindings can be unpacked into User/extensions/NAME, but their programs do not run.

### How much memory does vscode-blood use compared to Visual Studio Code?

In measurements by this project on a MacBook with 8 GB of memory using an unshown 1200 x 800 point double-resolution window, memory at rest was 29 MB with no file, 33 MB with a 1 MB Python file (24 ms to open), and 93 MB with a 50 MB Python file (76 ms to open). Visual Studio Code itself was not measured by this project because a fair comparison needs a visible window and the sum across all of Visual Studio Code's processes.

## Licence

MIT, like the source code of VS Code it is based on: see [LICENSE](LICENSE). The icon font, the
key binding list and the grammars have their own licences: see
[ThirdPartyNotices.txt](ThirdPartyNotices.txt).
