# Features compared with VS Code

Compared with Code - OSS 1.152.0. A row says **works** only if an automatic test ran and passed;
the test is named. Tests in quotes are run by `blood test`, "smoke" is `./vscode-blood --smoke`.

- **works**: tested. - **partly**: some of it works, the note says what.
- **untested**: there is code, but no test shows that it works.
- **missing**: nothing there. - **cannot**: not possible, with the reason.

## Editor

| Feature | State | Test or note |
| --- | --- | --- |
| Text buffer for small and large files | works | 77 cases from VS Code, "random edits agree with a plain copy"; 50 MB with `--measure` |
| Undo and redo | works | "undo stops between words like VS Code", "several edits at once undo exactly". Invalid UTF-8 is not restored exactly |
| Cursor undo and redo | works | "cursor undo and redo" |
| Encodings: UTF-8, UTF-8 with BOM, UTF-16 | partly | "encodings survive a round trip". No others, and no command to change it |
| LF and CRLF | works | "mixed line breaks become the most used kind"; the command to change it is only run by "every command in the palette does something" |
| Moving and deleting by word and part of a word | works | "words: ..." and "word parts: ...", from VS Code. No locale-aware words |
| Many cursors, with mouse and keys | works | "the mouse selects, adds cursors, folds and scrolls", "adding occurrences" |
| Column selection | untested | Shift+Alt+drag and the commands |
| Copy, move lines | works | "copy lines: ...", "move lines: ...", from VS Code |
| Delete, join, sort, duplicate, indent lines, transpose, change case, trim | partly | Run by "every command in the palette does something"; results not all checked |
| Line and block comments | works | "comment: ...", "block comment: ...", from VS Code |
| Closing brackets and quotes by itself | works | "typing, saving and closing", smoke |
| Indentation while typing | partly | From the language configuration; not compared with VS Code's cases |
| Matching brackets | partly | "brackets"; most, not all, of VS Code's cases |
| Bracket pair colours and guides | missing | |
| Folding by indentation and `#region` | works | "folds by indentation" (29 cases from VS Code), "the mouse selects..." |
| Folding by syntax, or of a selection | missing | Needs language servers |
| Find and replace, regular expressions, case, whole words, keeping case | works | "finding text", "replacement patterns", "preserving case", "find and replace in a file and in all files" |
| Find in selection, history of searches | missing | |
| Copy and paste inside the program | works | smoke |
| Clipboard shared with other programs | untested | Tests must not touch the user's clipboard |
| Copy with colours, paste as | missing | |
| Accents with dead keys | works | "input methods and dead keys", smoke (Option+E, then E, through the real input system) |
| Input methods, emoji panel | partly | "input methods and dead keys" and smoke make the calls that macOS makes. No real Japanese or Chinese input method was used, and the panel itself was never opened. Unfinished text at the end of a wrapped row can run out of sight until it is finished |
| Blinking cursor, cursor styles, smooth scrolling | missing | The cursor is a steady line |
| Word wrap | works | 16 tests with 65 cases from VS Code ("line breaks: ..."), "cursors move by rows where lines are broken", "home and end stop at the row, then at the line", "rows of broken lines, with folds and after edits", "long lines are broken, and everything finds its row", "markdown is wrapped at the edge of the editor", "the settings for word wrap and for restoring windows", smoke. All four modes, column and indentation; wide characters count as two columns |
| Word wrap: `wrappingStrategy: advanced`, `wordBreak`, wrap indicator, wrapping at `\n`, column selection by rows | missing | |
| Very long lines without word wrap | partly | Only the first 10,000 characters are drawn, as in VS Code |
| Minimap, sticky scroll, rulers, visible whitespace | missing | |
| Indentation guides, current line, line numbers | partly | Drawn and checked by eye in pictures. No relative numbers, no active guide |
| Snippets, Emmet | missing | |
| Completion, hover, parameter hints, code actions, inlay hints, code lens | missing | Need language servers |
| Diff editor, merge editor | missing | |
| Right to left text, ligatures | missing | |
| Drag and drop of text, context menus | missing | |

## Files, tabs and window

| Feature | State | Test or note |
| --- | --- | --- |
| Explorer with folders, hidden files by `files.exclude` | works | "files are made and renamed in the explorer", smoke |
| New file, new folder, rename | works | same |
| Move to Trash | partly | Asking is tested; the move itself is untested |
| Drag and drop, copy and paste of files, comparing | missing | |
| File icon themes | missing | One icon for all files |
| Tabs, preview tabs, reopening closed ones | works | "typing, saving and closing" |
| Pinned tabs, dragging tabs, tab history (Ctrl+Tab list) | missing | |
| Split editors side by side | works | "the same file in two groups" |
| Splits above each other, grid, floating windows | missing | |
| Saving, asking about unsaved changes | works | "typing, saving and closing", smoke |
| Save As, open panel | untested | macOS panels cannot be driven without a window |
| Unsaved text comes back after a crash | works | "unsaved text comes back after a crash", "typing without a pause is kept, too", "a restored text does not overwrite a newer file unasked", smoke (a second copy is killed with SIGKILL). Kept 1 second after the last change, or 5 seconds after the first; files over 20 MB after 5 and 25. What was typed since then is lost |
| Hot exit (`files.hotExit`) | works | "quitting keeps unsaved text, and not saving drops it", "quitting asks if the text could not be kept", smoke |
| Restoring folder, tabs, groups and cursors | works | "unsaved text comes back after a crash", smoke. Not restored: undo history, folds, side bar, window size. `window.restoreWindows` knows only `all` and `none`: "the settings for word wrap and for restoring windows" |
| Several running copies on one user folder | works | "several running copies do not take each other's text", smoke (nine real copies on one user folder, eight of them killed: each text is there once, and that of the running copy is not touched). Settings are changed one copy at a time: "a setting is never written over a file that cannot be read" |
| Auto save | missing | |
| Reloading files changed on disk | untested | Checked every two seconds while in front |
| Several windows, multi-root workspaces | missing | |
| Local history, timeline, outline, open editors | missing | |
| Breadcrumbs | partly | Shown, not clickable |
| Status bar | partly | Position, indentation, encoding, line breaks, language: smoke |
| Menu bar | untested | A shorter menu than VS Code's |
| Panel: showing, hiding, changing its height, full size | works | "the terminal opens, runs commands and closes", "scrolling, the size of the panel...", smoke. It holds only the terminal: problems, output, debug console and ports are missing, and it stays at the bottom |
| Notifications, zen mode, moving the side bar and the panel | missing | Messages appear in the status bar |
| Zoom | untested | |

## Search

| Feature | State | Test or note |
| --- | --- | --- |
| Quick open, with fuzzy matching | works | "quick open, the palette and go to line", smoke |
| Command palette | works | same. 166 commands; VS Code has far more |
| Go to line and character | works | same |
| Go to symbol | missing | |
| Search and replace in all files, `.gitignore`, `search.exclude` | works | "find and replace in a file and in all files", smoke |
| Fields for files to include and exclude | missing | The settings work |
| Search editor, tree view of results | missing | |

## Languages and colours

| Feature | State | Test or note |
| --- | --- | --- |
| TextMate grammars | works | "scopes and colours are those of VS Code, part 1" to "part 8": 109 files, 3 themes |
| Languages with colours | works | The languages that come with VS Code |
| Semantic colours | missing | Need language servers |
| Embedded languages | partly | Colours work; comment commands use the outer language |
| Recognising a language by name and first line, `files.associations` | partly | Python and JavaScript in tests |
| Recognising it from the content | missing | |
| Problems, formatting, go to definition, references, rename | missing | |

## Settings, key bindings, themes

| Feature | State | Test or note |
| --- | --- | --- |
| `settings.json` with comments, user, folder and per language | works | "layers and languages", "changing one setting keeps the rest of the file", "settings and key bindings of the user" |
| Settings that have an effect | partly | 34: `editor.` wordWrap, wordWrapColumn, wrappingIndent, wordWrapBreakAfterCharacters, wordWrapBreakBeforeCharacters, fontSize, fontFamily, lineHeight, tabSize, insertSpaces, detectIndentation, autoClosingBrackets, autoSurround, autoIndent, emptySelectionClipboard, guides.indentation, lineNumbers, matchBrackets, scrollBeyondLastLine, selectionHighlight, wordSeparators; `files.` associations, exclude, hotExit, insertFinalNewline, trimTrailingWhitespace; `search.` exclude, smartCase, useIgnoreFiles; explorer.autoReveal, window.restoreWindows, window.title, window.zoomLevel, workbench.colorTheme |
| `keybindings.json`, chords, `when`, removing with `-` | works | "key bindings", "when clauses", "settings and key bindings of the user" |
| Default key bindings for macOS | partly | 174. The `when` clauses were written for this port, not taken from VS Code |
| Settings editor and key binding editor | missing | The files open as text |
| Colour themes that come with VS Code | works | Default themes only: "quick open...", smoke, "scopes and colours..." |
| Following the system's light or dark mode, `workbench.colorCustomizations` | missing | |
| Product icon themes, profiles, settings sync | missing | Sync needs Microsoft's service |

## Terminal

All tests run real programs in a real pseudo-terminal, with an empty home folder.

| Feature | State | Test or reason |
| --- | --- | --- |
| Running a shell, typing, exit codes | works | "the terminal opens, runs commands and closes", "a program runs in a terminal", smoke (zsh as a login shell) |
| Full-screen programs, alternate screen | works | "an editor runs, and leaves the screen as it was" (vi) |
| 16, 256 and own colours, bold, italic, reversed, underlined | works | "colours, wide characters and a new size", "colours of the terminal", smoke. Not done: `minimumContrastRatio` (4.5 in VS Code), blinking text, colours that programs redefine |
| Wide characters, emoji | works | "colours, wide characters and a new size"; the picture was looked at |
| New size, also while a program runs | works | the same test, "split terminals, groups and closing them", smoke |
| Large output | works | "large output arrives whole, and old lines are forgotten" (6 MB), smoke (200,000 lines). `scrollback` is rounded up to whole blocks of lines |
| Ctrl+C, control and function keys, keys sent as sequences | works | "ctrl+c stops the program in front and not the shell", "keys that belong to the program and keys that belong to the window", smoke |
| Keys that go past the shell, `commandsToSkipShell` | partly | The list of VS Code: same test. The setting itself is untested |
| Accents and input methods | partly | The calls that macOS makes, same test. No real input method was used |
| Closing: nothing stays behind | works | "a program that ignores hanging up is ended, with all its children", "children stay behind when the shell went first, until they are ended", "split terminals, groups and closing them", smoke. Programs get half a second, then they are killed. Different from VS Code: that includes programs started with `nohup`, unless the shell itself had ended before. Not tested: what is left if this program is killed with SIGKILL |
| Several terminals, groups, splits, the list | works | "split terminals, groups and closing them", smoke. Splits are equally wide; dragging and `resizePane...` are missing |
| Selecting with the mouse, copying | works | "words and what is selected", "copying, pasting and selecting with the mouse" |
| Pasting, with a question before several lines | works | the same test. "Do not ask me again" is missing |
| Mouse for programs that ask for it | works | clicks: "scrolling, the size of the panel..."; moving and the wheel are untested |
| Scrolling, `clear` | works | "scrolling, the size of the panel and running text of the editor", "copying, pasting..." |
| Links to files and web pages with Cmd+click | partly | "files and web pages in the terminal open with cmd and a click". No underline under the pointer, and no names with spaces |
| Running the selected text or the active file | partly | The selected text: "scrolling, the size of the panel..."; the file is untested |
| Profiles, `env.osx`, `cwd`, `defaultProfile.osx` | works | "which shell is started, and with what". The shell gets `TERM_PROGRAM=vscode-blood` |
| Renaming, shape of the cursor, `macOptionIsMeta`, `copyOnSelection`, Option+click | untested | |
| Shell integration, command marks, sticky scroll, completion | missing | Jumping between commands works only if the shell marks its prompts itself; untested |
| Find in the terminal | missing | |
| Terminals that survive a restart, terminals in the editor area | missing | |
| `fontFamily` of the terminal, blinking cursor, bell, pictures | missing | The terminal uses the font of the editor |

## Everything else

| Area | State | Note |
| --- | --- | --- |
| Tasks, problem matchers | missing | C |
| Git: changes, staging, commit, branches, blame, gutter marks | missing | D |
| GitHub: sign-in, pull requests, issues | missing | J. Needs an app registered by the owner |
| Language servers | missing | E |
| Debugger | missing | F |
| Test explorer | missing | |
| Extensions: themes, grammars, languages, key bindings | partly | The ones that come along load; unpacked ones in the user folder are untested |
| Extensions: snippets, settings, menus, views | missing | |
| Extensions with a program | missing | See EXTENSIONS.md |
| Installing from Open VSX, `.vsix` files | missing | I |
| Installing from Microsoft's marketplace | cannot | Its terms allow Microsoft's products only |
| Extensions with native Node modules | cannot | They are built for Node.js |
| Closed Microsoft extensions, for example C# Dev Kit | cannot | Licence. Others, such as Pylance and Copilot, are to be checked |
| Chat, agents, inline suggestions | missing | Copilot itself: see above |
| Remote: SSH, containers, tunnels, WSL | missing | VS Code's remote extensions are closed |
| Notebooks | missing | |
| Markdown preview, image, video and PDF viewers, browser | missing | |
| Screen readers, high contrast checks | missing | VoiceOver sees nothing in the window |
| Display languages other than English | missing | |
| Command line | partly | `-g`, `--user-data-dir`, `--list-extensions`, `--version`, `--help`. None is covered by `blood test`; `--goto` is untested. No `--diff`, `--wait`, `--install-extension` and others |
| Telemetry | missing | On purpose |
| Automatic updates | missing | |
| Linux and Windows | missing | |
