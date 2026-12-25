# Extensions: what is possible

A VS Code extension is a folder with a `package.json`. Some only describe things, others bring a
JavaScript program that expects Node.js and the `vscode` module.

## Where extensions may come from

- **Not from Microsoft's marketplace.** Its [terms](https://cdn.vsassets.io/v/M264_20251020.18/_content/Microsoft-Visual-Studio-Marketplace-Terms-of-Use.pdf)
  allow its offerings only in Microsoft's own products and services. This program is not one.
- **[Open VSX](https://open-vsx.org)** is the open alternative, run by the Eclipse Foundation. Each
  extension there has its own licence. Its terms and limits must be read again before the client is
  written, and its address should be a setting.
- **`.vsix` files** the user already has, if their licence allows it.
- Some of Microsoft's extensions are closed and licensed for its own products only. The licence of
  C# Dev Kit says so; Pylance and Copilot must be assumed to be the same until their licences are
  checked. They will not be supported, and no way around a licence check will be built.

## The options for programs

| | For | Against |
| --- | --- | --- |
| 1. Descriptions only: themes, grammars, languages, snippets, key bindings, settings | No JavaScript at all. Themes, grammars, languages and key bindings already load | Most popular extensions have a program |
| 2. Native clients for language servers (LSP) and debuggers (DAP) | Covers much of why people install language extensions, for every server that is a normal program | Many servers are themselves written for Node.js; those need it installed |
| 3. JavaScriptCore, which is part of macOS, with the `vscode` API and Node modules written in Blood | No Node.js and no Electron. Memory only when an extension runs | Very large: the `vscode` API has thousands of members, and extensions use `fs`, `path`, `child_process`, `net`, `http`, `stream` and `worker_threads`. Native `.node` modules can never load |
| 4. The user's own Node.js as a separate process running VS Code's extension host | Best compatibility | Breaks the rule "no Node", and costs the memory this port wants to save |
| 5. A web view for extensions with their own pages | WebKit is part of macOS | Each page costs a web process. Only together with 3 |

## Decision

1 and 2 first. Then 3 as an experiment with a measured goal: take 50 popular extensions from Open
VSX, load them, and count which activate and which of their commands work, before promising
anything. It runs in its own process, so that a broken extension cannot take the editor down.
4 is left out unless the owner changes the rule.

"All extensions" is not reachable: native modules, closed extensions and those tied to Microsoft's
services stay out whatever is built.
