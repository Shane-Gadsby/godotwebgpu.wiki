Answers to common questions about braced GDScript (`.gdb`).

### Is this a new language?

No. A `.gdb` file is loaded by the same GDScript implementation as a `.gd` file; only the tokenizer reads it
differently. The parser, analyzer, warnings, bytecode and debugger are shared, and so is every limitation of GDScript.

### Does it change performance?

No. Both kinds of file compile to the same bytecode. In exports, `.gdbc` uses the same binary-token format as `.gdc`.

### Can I use both `.gd` and `.gdb` in one project?

Yes. They extend, preload and call each other, and a `class_name` in either is global. See
[Mixing and Exporting](Braced-GDScript-Mixing-and-Exporting).

### How do I convert a whole project?

1. Commit first, so the conversion is one reviewable change.
2. In the FileSystem dock, right-click `res://` (or the folders you want) and choose
   **Convert to Braced GDScript (.gdb)**. Scenes, resources, autoloads and paths in other scripts are updated, and a
   report lists anything that was skipped.
3. Optionally add an `.editorconfig` with your style and format everything once:
   `godot --headless --gdscript-format .`
4. Run the project and its tests.

The command-line converter (`--gdscript-convert`) does not update references in other files, so use the editor
action for a whole project.

### The converter refused a file

The converter checks that its output parses to the same syntax tree as its input, and leaves the file alone when it
does not, with `the converted code would not mean the same thing`. In practice this happens for files that do not
compile in the first place. Fix the error and convert again.

### Why is `{` on its own line an error?

Because braces also write dictionaries. A `{` after a header (`if x {`) can only be a block, but a `{` at the start of
a line is where a dictionary statement or a dictionary match pattern starts. Supporting both styles would mean
guessing. The error message says where to move the brace.

### Why does my multi-line condition fail?

A line break still ends a statement in a `.gdb` file, as in a `.gd` file. Wrap the condition in parentheses, where
line breaks are free, or end the line with `\`:

```gdscript
func can_jump(on_floor: bool, stamina: float) -> bool {
    if (on_floor and
            stamina > 0.0) {
        return true
    }
    return false
}
```

### Why does `(x) => { "a": x }` not return a dictionary?

After `=>`, a `{` always opens the lambda's block body. Write `(x) => ({ "a": x })` to return a dictionary.

### Why both `else if` and `elif`, `&&` and `and`, `//` and `#`?

So existing GDScript can be pasted into a `.gdb` file and only needs its blocks changed. The formatter can settle on
one spelling for you through the `gdscript_*_style` keys in `.editorconfig`, and the converter maps them back for
`.gd` files.

### Can stock Godot open my project?

Not the `.gdb` scripts; they need this fork's engine. Convert the project back to `.gd` to share it with someone on
stock Godot. Exported games are unaffected, since they include the engine they were exported with.

### My exported game cannot load its scripts

The export template was built without braced GDScript (`gdscript_braces=no`), or before it was merged. Use templates
from the same build as the editor. See [Mixing and Exporting](Braced-GDScript-Mixing-and-Exporting#export-templates).

### What about tools that read GDScript source?

Tools that go through the engine work: the language server, `--doctool`, the editor's help, and POT generation for
translations. Tools that parse `.gd` files themselves (gdtoolkit's `gdlint` and `gdformat`, the official VS Code
extension's grammar, documentation generators that read source) do not know `.gdb`. Editors built on tree-sitter can
use the `godot-gdb-tree-sitter` grammar; see [Editors](Braced-GDScript-Editors).

### Why not real JavaScript or TypeScript?

That was assessed before braced GDScript was built, as a `.gdj` language: ES6+ in Godot scripts without embedding a
JavaScript engine. It cannot work as asked. Whatever runs ES6+ correctly is a JavaScript engine, however it is
packaged, and mapping JavaScript syntax onto GDScript semantics produces code that looks like JavaScript but behaves
like GDScript wherever the two differ (`5 / 2` is `2`, closures capture by value, there are no exceptions, `==` does
not convert types). Braced GDScript takes only the spellings that mean exactly what a GDScript construct means. For
real JavaScript or TypeScript, embed an engine through an existing module such as
[GodotJS](https://github.com/godotjs/GodotJS); it can sit in the same project as `.gdb` scripts.

### Which spellings were left out?

`let`, `function`, `this`, `?.`, `??`, `===`, `!==`, `++`, `--`, C-style `for`, `switch`/`case`, template strings
and braces around a whole file. The reasons are in
[Language](Braced-GDScript-Language#not-supported).

### How do I report a formatter problem?

If the formatter reports an `Internal formatter error`, it left the file unchanged. Report it with the file. Running the
formatter with `GDSCRIPT_FORMAT_DEBUG=1` prints the rejected result and where it went wrong.

## See also

- [Braced GDScript](Braced-GDScript)
- [Braced GDScript Language](Braced-GDScript-Language)
- [Braced GDScript Mixing and Exporting](Braced-GDScript-Mixing-and-Exporting)
