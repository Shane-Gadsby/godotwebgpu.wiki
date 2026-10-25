Using `.gd` and `.gdb` scripts in one project, and how exports, export templates and web exports handle `.gdb` files.

## Mixing .gd and .gdb

`.gd` and `.gdb` files are both `GDScript` resources, loaded by the same language. Inside one project:

- A `class_name` declared in either kind of file is a global class for both.
- Either kind can `extends`, `preload` or `load` the other, by class name or by path.
- Scenes, autoloads and resources refer to `.gdb` scripts the same way as to `.gd` scripts.
- A `.gd` file and a `.gdb` file with the same base name can sit in the same folder; they are separate scripts.

For example, a braced global class:

```gdscript
// shape_base.gdb
class_name ShapeBase extends RefCounted

var counter := 0

func bump() -> int {
    counter += 1
    return counter
}
```

and an indented script that extends it:

```gdscript
# labeled_shape.gd
extends ShapeBase


func bump() -> int:
	return super() * 10
```

Each file keeps its own syntax: braced spellings such as `c ? a : b`, `//` comments and arrow lambdas work only in
`.gdb` files.

You can convert a project a few scripts at a time. See
[Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion#converting-between-gd-and-gdb).

## Exporting

Nothing changes in the export preset. The GDScript export plugin treats `.gdb` scripts like `.gd` scripts, according
to **GDScript Export Mode** on the preset's **Scripts** tab:

| GDScript Export Mode | `.gd` scripts ship as | `.gdb` scripts ship as |
| --- | --- | --- |
| Text (easier debugging) | `.gd` source | `.gdb` source |
| Binary tokens (faster loading) | `.gdc` | `.gdbc` |
| Compressed binary tokens (smaller files), the default | `.gdc` | `.gdbc` |

`.gdbc` is the same binary-token format as `.gdc`. The braces are already translated when it is written, so a
`.gdbc` file loads like an indented script, with the line numbers of the `.gdb` source. The separate extension keeps
`foo.gd` and `foo.gdb` in one folder from colliding. The exported project refers to the original `res://...gdb` paths,
which are remapped to the `.gdbc` files.

Runtime errors and the debugger report `.gdb` file names and line numbers in exported projects too.

Bytecode and performance are the same for both kinds of script.

## Export templates

The export template must be built with braced GDScript, like the editor that exports the project:

- Release templates from v1.5 onwards, and any template built from this fork with the default `gdscript_braces=yes`,
  load `.gdb` and `.gdbc` files.
- A template built with `gdscript_braces=no`, or before braced GDScript was merged (tag `gdb-1.0`), has no loader for
  `.gdb` or `.gdbc` files. The export does not warn about this; the exported project fails to load those scripts and
  reports an error for each one when it runs.

`./build-linux.sh` passes one `gdscript_braces` value to the editor and every template it builds, so its outputs always
agree. When you build with plain SCons, build the editor and the templates with the same setting. An editor built with
`gdscript_braces=no` cannot open `.gdb` files at all.

Projects without `.gdb` files are unaffected by the option.

## Web exports

Web exports handle `.gdb` scripts like every other platform: with the default export mode they ship as `.gdbc`
inside the `.pck`. The web templates must be built with braced GDScript (the default), from the same tree as the
editor that exports. Web templates built before braced GDScript was merged cannot load `.gdb` scripts; rebuild them
together with the editor.

The web scene smoketest covers this: it exports `webgpu_tests/braced_gdscript/fixture_project` (a `.gdb` main scene
and autoload, `class_name` and `extends` across `.gd` and `.gdb`, and the braced-only syntax) with binary tokens and
runs it in Chrome and Firefox. The project prints `[GDB-CHECK] PASS` when every check succeeds.

## Sharing a project with stock Godot

Stock Godot cannot load `.gdb` files. To hand a project to someone using stock Godot, convert it back with
**Convert to GDScript (.gd)** on `res://`; the conversion is lossless. Exported games are not affected, since they
include the engine they were exported with.

## See also

- [Braced GDScript](Braced-GDScript)
- [Braced GDScript Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion)
- [Braced GDScript FAQ](Braced-GDScript-FAQ)
