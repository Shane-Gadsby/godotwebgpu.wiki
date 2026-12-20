Editing `.gdb` files in the Godot editor, JetBrains Rider, VS Code and tree-sitter based editors.

| Editor | Highlighting | Completion and navigation | Formatting | Where it comes from |
| --- | --- | --- | --- | --- |
| Godot editor | yes | yes | yes | built in |
| JetBrains Rider | yes | yes, offline | yes, through the engine | [godot-gdb-rider](https://github.com/Shane-Gadsby/godot-gdb-rider) |
| VS Code | yes | through Godot's language server | yes, through the engine | [godot-gdb-vscode](https://github.com/Shane-Gadsby/godot-gdb-vscode) |
| Neovim, Helix, Zed | yes (tree-sitter) | through Godot's language server | through the command line | [godot-gdb-tree-sitter](https://github.com/Shane-Gadsby/godot-gdb-tree-sitter) |

The Rider plugin and the VS Code extension are attached to each
[release](https://github.com/Shane-Gadsby/godotwebgpu/releases) as `godot-gdb-rider-<version>.zip` and
`godot-gdb-<version>.vsix`. `./build-linux.sh` also builds both from sibling checkouts of their repositories into
`builds/<version>/editor_plugins/`.

## Godot editor

`.gdb` scripts open in the script editor like `.gd` ones, with highlighting, completion, go to definition,
documentation, warnings, breakpoints and the debugger. For `.gdb` files:

- **Typing.** Enter after `{` indents the new line. Typing `}` on a line of its own lines it up with its opener.
  **Toggle Comment** (`Ctrl+K`) uses `//`.
- **Reformat Code** (**Edit > Reformat Code**, `Ctrl+Alt+L`) formats the selection or the whole file. **Editor
  Settings > Text Editor > Behavior > Files > Reformat Code On Save** formats on every save. See
  [Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion#in-the-godot-editor).
- **Auto Indent** (**Edit > Indentation > Auto Indent**) re-indents the selection from its braces.
- **New scripts.** The Create Script dialog accepts a `.gdb` path. **Project Settings > Editor > Script > Braced
  GDScript By Default** (an advanced setting) makes `.gdb` the default extension for new GDScript files. Script
  templates, including your own in `res://script_templates/`, are converted to braces when used for a `.gdb` file.
- **Signal callbacks.** Connecting a signal from the **Node** dock writes the new function with braces, and finds an
  existing one in a `.gdb` file instead of adding it again.
- **Converting.** Right-click scripts or folders in the FileSystem dock: **Convert to Braced GDScript (.gdb)** or
  **Convert to GDScript (.gd)**. References in scenes, resources, project settings and other scripts follow.
- **Code regions.** `#region` and `#endregion` fold as in `.gd` files.

## JetBrains Rider

The plugin makes `.gdb` a dialect of the GdScript language that Rider bundles, so Rider's own GdScript support
(completion, navigation, rename, inspections) works on `.gdb` files, and `.gd` and `.gdb` files see each other. It
needs Rider 2026.2 or newer, with Rider's bundled Godot support enabled (the default).

### Install

1. Get the plugin zip, `godot-gdb-rider-<version>.zip`, from a release, or build it from the repository with
   `./gradlew buildPlugin` (JDK 21; it builds against the Rider named by `riderPath` in `gradle.properties`, or
   `-PriderPath=...`). The built zip is in `build/distributions/`.
2. In Rider, open **Settings > Plugins**, click the gear icon, choose **Install Plugin from Disk...**, select the zip
   and restart Rider.
3. In **Settings > Tools > Braced GDScript**, set the Godot executable to an editor build of this fork. If it is
   empty, the plugin uses the `GODOT_GDB` environment variable, then `godot` on the `PATH`. Until one is found,
   Reformat Code only re-indents `.gdb` files by brace depth, and a banner says so.
4. Optional: **Settings > Tools > Actions on Save > Reformat code** formats on save.

### Features

| Feature | Provided by | Needs |
| --- | --- | --- |
| Highlighting, brace matching, folding, commenting, Enter and `}` indentation, live templates (`func`, `if`, `ife`, `for`, `while`, `match`, `lambda`, `prop`, `class`) | the plugin | nothing |
| Completion, go to declaration, Find Usages, rename, structure view, parameter info, inlay hints, Rider's GdScript inspections, and `.gd`/`.gdb` files referring to each other | Rider's GdScript support, which the plugin feeds `.gdb` files to | nothing (works offline) |
| Code Rider generates comes out braced: override completion, Create method, Add match branches, pasted `.gd` code | the plugin, which converts each inserted `:` block header into a `{ }` block in the same undo step | nothing |
| Inspections with quick-fixes: `{` on the line after its header, a `:` block header, unbalanced brackets | the plugin | nothing |
| Intentions: `elif` and `else if`, `c ? a : b` and `a if c else b`, `func` and `=>` lambdas, Convert file to `.gd`/`.gdb` (paths in other files and the `.uid` file follow) | the plugin; file conversion uses the engine | the Godot executable, for converting |
| Postfix templates (`.if`, `.for`, `.while`, `.match`, `.not`, `.var`, `.return`, `.await`, `.print`, `.par`), Surround With `if`/`for`/`while` | the plugin | nothing |
| Quick Documentation from `///`, `##` and `/** */`, breadcrumbs, sticky lines, TODO items in `//` and `/* */` comments | the plugin, on top of Rider's | nothing |
| Reformat Code on a file or selection, Reformat File, format on save (including changed lines only) | the engine's formatter, kept running as a format server | the Godot executable |
| Engine diagnostics and hover | Godot's language server; its completion, navigation and formatting are turned off for `.gdb` because Rider already provides them | a running Godot editor with the project open |
| A banner when the Godot executable reads a different braced syntax version than the plugin | the plugin | the Godot executable |

Indentation settings are in **Settings > Editor > Code Style > GDScript (braced)** and are passed to the engine
formatter. Every other style setting comes from `.editorconfig`.

- **Drag and drop.** Drag a file from the project tree into a `.gd` or `.gdb` script and hold `Ctrl` as you drop it. On a
  blank line it writes `const PLAYER = preload("res://player.tscn")`, inside a line just the `preload(...)`. Without `Ctrl`,
  Rider opens the file.
- **Engine classes stay current.** When the Godot executable is rebuilt or replaced, its new classes and members resolve as soon
  as you switch back to Rider.

### Known limits

- Rider's own analysis reads `c ? a : b` with the operands in other roles. Navigation and completion inside a
  ternary work, but the type Rider infers for the whole ternary may be the condition's.
- An arrow lambda whose body calls a function that returns nothing, such as `() => print("x")`, is read as a
  `return` of that call, so Rider may warn about returning a void value. The engine accepts it.

## VS Code

The extension provides highlighting (a TextMate grammar), `//` and `/* */` comments, bracket matching and
auto-closing, indentation on `{` and `}`, **Format Document**, **Format Selection** and format on save (including the
"modifications" mode) through the engine's formatter, and syntax errors while you edit. VS Code's tab size and
spaces/tabs setting are passed to the formatter; everything else comes from `.editorconfig`. It needs VS Code 1.85 or
newer.

1. Get `godot-gdb-<version>.vsix` from a release, or package it from the repository with
   `npx @vscode/vsce package --no-dependencies --allow-missing-repository`.
2. In the Extensions view, open the **...** menu, choose **Install from VSIX...** and select the file.
3. Set `gdscriptBraced.godotPath` to an editor build of this fork. If it is empty, the extension uses `GODOT_GDB`,
   then `godot` on the `PATH`. `gdscriptBraced.checkSyntax` turns the syntax errors on or off.

The extension registers the language id `gdscript-braced`. For completion and navigation, point an LSP client (for
example the godot-tools extension) at Godot's language server, which accepts `.gdb` documents with the language id
`gdscript-braced` or `gdb`.

## Tree-sitter grammar

`godot-gdb-tree-sitter` is a tree-sitter grammar for `.gdb` files, with `highlights.scm` and `folds.scm` queries, for
editors that highlight, fold and select with tree-sitter, and for tools that need a syntax tree. It is based on
[tree-sitter-gdscript](https://github.com/PrestonKnopp/tree-sitter-gdscript). It has no connection to the engine;
formatting goes through the command line.

Build and test it from the repository:

```bash
npm install
npx tree-sitter generate
npx tree-sitter test
npx tree-sitter parse path/to/file.gdb
```

### Neovim (nvim-treesitter)

```lua
local parsers = require("nvim-treesitter.parsers").get_parser_configs()
parsers.gdb = {
  install_info = { url = "/path/to/godot-gdb-tree-sitter", files = { "src/parser.c", "src/scanner.c" } },
  filetype = "gdb",
}
vim.filetype.add({ extension = { gdb = "gdb" } })
```

Then copy `queries/*.scm` to `queries/gdb/` on the runtimepath.

### Helix

In `languages.toml`:

```toml
[[language]]
name = "gdb"
scope = "source.gdb"
file-types = ["gdb"]
comment-tokens = ["//", "#"]
block-comment-tokens = { start = "/*", end = "*/" }
indent = { tab-width = 4, unit = "    " }
formatter = { command = "godot", args = ["--headless", "--gdscript-format", "--stdin", "--stdin-path", "%{buffer_name}"] }

[[grammar]]
name = "gdb"
source = { path = "/path/to/godot-gdb-tree-sitter" }
```

Then run `hx --grammar build` and copy `queries/` to `runtime/queries/gdb/`.

`.gdb` is also the extension of some unrelated file formats. An editor that guesses the language from the extension
alone may need the association set per project.

## Other editors

Any editor with an LSP client can use Godot's language server for `.gdb` files (language id `gdscript-braced` or
`gdb`), including formatting through `textDocument/formatting`. Without one, format on save with
`godot --headless --gdscript-format --stdin --stdin-path <file>`, which reads the file on standard input and writes the
result to standard output.

On GitHub, a `.gitattributes` line `*.gdb linguist-language=GDScript` highlights most of a `.gdb` file as GDScript.

## Keeping plugins in step with the engine

The plugins do not link against the engine. An editor and a plugin from different builds work together as long as
they agree on the braced syntax version (`godot --headless --gdscript-braces-version`), which changes only when the
language does. Formatting always comes from the engine the plugin points at, so it follows that engine's rules even
when the plugin is older.

The Rider plugin compares its version with the engine's and shows a banner on `.gdb` files when they differ. The VS
Code extension and the tree-sitter grammar do not check; update them when the syntax version changes.

## See also

- [Braced GDScript Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion)
- [Braced GDScript Language](Braced-GDScript-Language)
- [Braced GDScript FAQ](Braced-GDScript-FAQ)
