The engine's GDScript formatter and converter: Reformat Code, the command line, the format server, the language server and `.editorconfig` settings.

One formatter, `GDScriptFormatter` in the GDScript module, formats both `.gd` and `.gdb` files. The script editor, the
command line, the language server and the Rider and VS Code plugins all run it, so every tool produces the same text.
The same code converts files between `.gd` and `.gdb`.

All the command-line options on this page are available in editor builds only, not in export templates.

## What the formatter does

Given this `.gdb` input:

```text
var speed=3
var table={"a":1,"b":[1,2,3]}
func _ready()->void{
print("hi",speed)
      if speed>5 and not is_inside_tree(){
  print( "fast" )
}
else{
print("slow")}
for i in range(3){if i==1{continue}
print(i)}
}
```

it writes this with the `js` preset:

```gdscript
var speed = 3
var table = { "a": 1, "b": [1, 2, 3] }

func _ready() -> void {
    print("hi", speed)
    if speed > 5 && !is_inside_tree() {
        print("fast")
    } else {
        print("slow")
    }
    for i in range(3) {
        if i == 1 { continue }
        print(i)
    }
}
```

and this with the `godot` preset:

```gdscript
var speed = 3
var table = {"a": 1, "b": [1, 2, 3]}


func _ready() -> void {
	print("hi", speed)
	if speed > 5 and not is_inside_tree() {
		print("fast")
	} else {
		print("slow")
	}
	for i in range(3) {
		if i == 1 { continue }
		print(i)
	}
}
```

- **Indentation.** In a `.gdb` file it comes from the braces: one level per block, plus a configurable number of
  levels inside `( )`, `[ ]` and dictionaries that span lines. In a `.gd` file indentation is the block structure, so
  the formatter keeps it and only converts between tabs and spaces.
- **Spacing** around binary operators and `=`, after commas, after `:` in type hints and dictionaries, none inside
  `( )` and `[ ]`; inside dictionary `{ }` as the preset says. `->`, `:=` and unary operators follow the GDScript
  style guide.
- **Braces.** `{` stays on the header line and `} else {` is joined. A short block written on one line stays on one
  line; anything else gets one statement per line.
- **Blank lines.** A set number around functions and classes; runs of blank lines elsewhere are cut to a maximum.
- **Long lines** over `max_line_length` (100 by default) are wrapped inside their brackets: the last outermost list
  on the line (arguments, parameters, an array, a dictionary) gets one item per line, until every line fits or nothing
  more can be wrapped. Subscripts and grouping parentheses are left alone, and so, in `.gd` files, is a list that
  contains a lambda. A line that cannot be wrapped inside brackets, such as a long string, stays long.
- **Trailing commas** after the last item of a list whose closing bracket is on its own line.
- **Alignment**, off by default: the `=` of consecutive `var` and `const` lines, trailing comments, dictionary values
  and the bodies of one-line `match` branches.
- **Spellings**, when the style asks for them: `and`/`&&`, `or`/`||`, `not`/`!`, `#`/`//` comments and
  `elif`/`else if`.
- **Line ends.** Trailing whitespace is removed, a final newline added, and line endings follow `.editorconfig`.

The formatter never rebuilds code from a syntax tree, so it cannot drop or reorder anything, and it does not reorder
members. Every result is checked before it is used: it must contain the same tokens as the input (with the spellings
above counted as equal) and must still parse. If a check fails, the file is left unchanged and an
`Internal formatter error` is reported. If the failure came from trailing commas, alignment or wrapping, the file is
formatted without those three rules instead, with a note naming the line. Setting `GDSCRIPT_FORMAT_DEBUG=1` prints a
rejected result and the first token where input and output differ.

The formatter refuses code that does not parse, and reports the first error with its line.

## Presets

The default, for `.gd` and `.gdb` files alike, is `rider`: the layout that JetBrains Rider's GDScript formatter gives with its
default code style. It keeps operators, comments, `elif` and trailing commas as written, indents with tabs and wraps at 120. It
does not copy Rider's own mistakes: `! a` and `~ a` (Rider ignores its own setting for unary operators), `a %b`, a space before
`;`, and an inner class's first `enum` or `const` losing its indentation, which breaks the file. The other two are stricter:

| Setting | `js` | `godot` |
| --- | --- | --- |
| Indentation | 4 spaces | tabs |
| Continuation inside `( )` | +1 level | +2 levels |
| Continuation inside `[ ]` and dictionaries | +1 level | +1 level |
| Dictionaries | `{ "a": 1 }` | `{"a": 1}` |
| Logical operators | `&&`, `\|\|`, `!` | `and`, `or`, `not` |
| Comments | `//`, `///` | as written |
| `elif` | `else if` | `elif` |
| Blank lines around functions and classes | 1 | 2 |
| Blank lines elsewhere, at most | 1 | 1 |
| Trailing commas | every multi-line list | arrays, dictionaries and enums |
| Line length | 100 | 100 |

`godot` follows the official
[GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html).
It can be used for `.gdb` files too.

## .editorconfig

The formatter reads [`.editorconfig`](https://editorconfig.org) files from the script's folder upwards, stopping at the
first one that sets `root = true`. Nearer files and later sections win, and their settings override the preset. For
example, at the project root:

```ini
root = true

[*.{gd,gdb}]
indent_style = space
indent_size = 4
end_of_line = lf
insert_final_newline = true

[*.gdb]
gdscript_preset = js
gdscript_operator_style = symbols
gdscript_comment_style = slashes
gdscript_elif_style = else_if
gdscript_trailing_commas = all
max_line_length = 100
```

Put comments on lines of their own. A comment after a value on the same line becomes part of the value, and the
setting is then ignored.

| Key | Values | Meaning |
| --- | --- | --- |
| `indent_style` | `tab`, `space` | Indentation character |
| `indent_size`, `tab_width` | number | Spaces per level; the width of a tab when measuring line length |
| `end_of_line` | `lf`, `crlf` | Line endings |
| `insert_final_newline` | `true`, `false` | End the file with a line break |
| `max_line_length` | number, `off` | Wrap longer lines; `off` never wraps |
| `gdscript_preset` | `rider` (default), `js`, `godot` | The preset the other keys adjust |
| `gdscript_operator_style` | `keep`, `words`, `symbols` | `and`/`or`/`not` or `&&`/`\|\|`/`!` |
| `gdscript_comment_style` | `keep`, `hash`, `slashes` | `#`/`##` or `//`/`///` |
| `gdscript_elif_style` | `keep`, `elif`, `else_if` | `elif` or `else if` |
| `gdscript_spaces_in_braces` | `true`, `false` | `{ "a": 1 }` or `{"a": 1}` |
| `gdscript_paren_continuation` | number | Extra indentation levels inside `( )` |
| `gdscript_bracket_continuation` | number | Extra indentation levels inside `[ ]` and dictionaries |
| `gdscript_blank_lines_around_members` | number | Blank lines around functions and classes |
| `gdscript_max_blank_lines` | number | Longest run of blank lines elsewhere |
| `gdscript_trailing_commas` | `keep`, `literals`, `all` | `literals`: arrays, dictionaries and enums; `all`: every list |
| `gdscript_align_assignments` | `true`, `false` | Line up the `=` of consecutive `var`/`const` lines |
| `gdscript_align_comments` | `true`, `false` | Line up trailing comments |
| `gdscript_align_dictionary_values` | `true`, `false` | Line up dictionary values |
| `gdscript_align_match_branches` | `true`, `false` | Line up the bodies of one-line `match` branches |

`keep` leaves each occurrence as written. `slashes` and `else_if` are braced spellings; in `.gd` files they act as
`keep`.

## In the Godot editor

- **Edit > Reformat Code** (`Ctrl+Alt+L`, `Cmd+Alt+L` on macOS) formats the selected lines when there is a
  selection, otherwise the whole file, as one undo step. The shortcut is
  **Editor Settings > Shortcuts > Script Text Editor > Reformat Code**.
- **Editor Settings > Text Editor > Behavior > Files > Reformat Code On Save**
  (`text_editor/behavior/files/reformat_code_on_save`, off by default) formats every GDScript file when it is saved.
- **Edit > Indentation > Auto Indent** on a `.gdb` selection re-indents it from its braces and changes nothing else.
  Unlike Reformat Code, it works on code that does not parse yet.

## From the command line

`--gdscript-format` formats files and folders in place. Folders are searched recursively for `.gd` and `.gdb` files;
folders whose names start with `.` (such as `.godot`) are skipped.

```bash
godot --headless --gdscript-format scripts/                  # format in place
godot --headless --gdscript-format --check scripts/          # report only; exit status 1 if anything would change
godot --headless --gdscript-format --check --diff scripts/   # also print a unified diff
godot --headless --gdscript-format --preset godot a.gdb      # use this preset instead of .editorconfig's
godot --headless --gdscript-format --indent-style space --indent-size 2 a.gdb
godot --headless --gdscript-format --stdin --stdin-path player.gdb < player.gdb > formatted.gdb
godot --headless --gdscript-format --stdin --stdin-path player.gdb --range 10:24 < player.gdb
```

| Option | Effect |
| --- | --- |
| `--check` | Write nothing; exit with status 1 if a file would change |
| `--diff` | With `--check`, print what would change as a unified diff |
| `--preset rider\|godot\|js` | Use this preset instead of the one `.editorconfig` names |
| `--indent-style tab\|space`, `--indent-size <n>` | Override `.editorconfig`; editors pass their own indentation this way |
| `--stdin` | Format standard input to standard output |
| `--stdin-path <path>` | The file the input belongs to: its extension selects `.gd` or `.gdb` rules and its folder selects the `.editorconfig`. Without it, the input is treated as a `.gd` file |
| `--range <first>:<last>` | With `--stdin`, format only these lines (repeatable). Refused when it would leave a `.gd` file's indentation inconsistent |

The exit status is 1 when a file has an error, or with `--check` when one would change.

### In CI

```yaml
- name: GDScript formatting
  run: godot --headless --gdscript-format --check .
```

As a [pre-commit](https://pre-commit.com) hook:

```yaml
- repo: local
  hooks:
    - id: gdscript-format
      name: gdscript-format
      entry: godot --headless --gdscript-format
      language: system
      files: \.(gd|gdb)$
```

## Converting between .gd and .gdb

Conversion is lossless in both directions. Before writing anything, the converter checks that the output parses to the
same syntax tree as the input, and leaves the file alone with
`Internal converter error: the converted code would not mean the same thing` when it does not.

- **`.gd` to `.gdb`** replaces indented blocks with braces and applies the target file's style (the `rider` preset unless
  `.editorconfig` says otherwise). Expressions such as `a if c else b` and `and`/`or`/`not` stay as written unless
  the style rewrites them.
- **`.gdb` to `.gd`** writes indented GDScript in the target's style (the `rider` preset by default) and turns every
  braced-only spelling into its `.gd` form: `c ? a : b` becomes `a if c else b`, `(x) => x * 2` becomes
  `func(x): return x * 2`, `//` becomes `#`, and `/** */` becomes `##` lines.

### In the editor

In the FileSystem dock, select scripts or folders, right-click, and choose **Convert to Braced GDScript (.gdb)** or
**Convert to GDScript (.gd)**. Scripts with unsaved changes are saved first. Each file is renamed through the dock, so
scenes, resources and project settings (autoloads, for example) that use it follow, and `preload`, `load` and
`extends` paths in other scripts are rewritten in the form they were written in (`res://` or relative). A file is
skipped, and listed in a report, when the target name already exists or the converter refuses it.

### From the command line

```bash
godot --headless --gdscript-convert to-gdb scripts/              # writes player.gdb next to player.gd
godot --headless --gdscript-convert to-gd --replace scripts/     # replaces each .gdb with a .gd
godot --headless --gdscript-convert to-gdb --keep-lines a.gd     # keep every statement on its line
godot --headless --gdscript-convert to-gd --stdin --stdin-path a.gdb < a.gdb > a.gd
```

| Option | Effect |
| --- | --- |
| `to-gdb`, `to-gd` | Direction (required, first) |
| `--replace` | Remove the originals and move their `.uid` files to the new names |
| `--keep-lines` | Keep every statement on the line it was on, which makes a diff easier to review |
| `--preset rider\|godot\|js` | Style of the output, instead of the one `.editorconfig` gives the target file |
| `--stdin`, `--stdin-path <path>` | Convert standard input to standard output |

Unlike the editor action, the command line does not rewrite paths in scenes, resources or other scripts. Use the
editor action for a whole project.

## Format server

Editor plugins that format often keep one process running instead of starting the engine for each request (about
0.3 s each):

```bash
godot --headless --gdscript-format-server
```

It reads requests from standard input until it closes. Each request and each response is a line holding the byte
length of a JSON object, followed by the object:

```text
25
{"id":1,"mode":"version"}
```

| Request field | Meaning |
| --- | --- |
| `text` | The source |
| `id` | Any value, returned in the response |
| `path` | The file the text belongs to (extension and `.editorconfig`); defaults to `stdin.gd` |
| `mode` | `format` (default), `to-gd`, `to-gdb` (convert) or `version` |
| `ranges` | A list of `[first, last]` line pairs, as `--range` |
| `indent_style`, `indent_size` | As the command-line options |
| `preset` | `rider`, `godot` or `js` |
| `keep_lines` | For conversion, as `--keep-lines` |

The response is `{"id", "ok": true, "text"}`, with a `note` when the fallback described above was used, or
`{"id", "ok": false, "line", "message"}`. For `version`, `text` is the braced syntax version.

## Language server

Godot's language server (**Editor Settings > Network > Language Server**, port 6005 by default) answers
`textDocument/formatting` for `.gd` and `.gdb` documents with the same formatter. The file's `.editorconfig` sets the
style, and the client's `insertSpaces` and `tabSize` options apply on top. It accepts `.gdb` documents opened with the
language id `gdscript-braced` or `gdb`.

## Syntax version

`godot --headless --gdscript-braces-version` prints the version of the braced syntax the engine reads: `1` for the
current syntax, `0` for a build without braced GDScript. It changes only when what a `.gdb` file means changes (the
rule for when `{` opens a block, or a braced spelling), not when formatting rules change. Plugins that read `.gdb`
files themselves are written for one version; see
[Braced GDScript Editors](Braced-GDScript-Editors#keeping-plugins-in-step-with-the-engine).

## See also

- [Braced GDScript Language](Braced-GDScript-Language)
- [Braced GDScript Editors](Braced-GDScript-Editors)
- [Braced GDScript Mixing and Exporting](Braced-GDScript-Mixing-and-Exporting)
