GDScript written with `{ }` blocks instead of indentation, in `.gdb` files.

Braced GDScript is the same language as GDScript: the same keywords, types, classes, signals, annotations, analyzer,
bytecode and debugger. Only the way blocks are written changes, plus a few spellings borrowed from JavaScript-style
languages: `//` and `/* */` comments, `else if`, the ternary `c ? a : b` and arrow lambdas `(x) => x * 2`.

A `.gdb` file is loaded by the same `GDScriptLanguage` as a `.gd` file. Only the tokenizer reads it differently, so
`.gd` and `.gdb` scripts can extend, preload and call each other in one project.

## Why

Indentation in a `.gdb` file carries no meaning. You can paste code at any indentation, write a block on one line,
and let the formatter lay the file out. People who mostly work in brace languages can write Godot scripts in that
style without embedding a second scripting runtime; the result runs as ordinary GDScript.

## Example

The same script written both ways. The `.gdb` version is what the converter produces from the `.gd` one.

`player.gd`:

```gdscript
extends CharacterBody2D

## Pixels per second.
@export var speed := 300.0

var health := 100:
	set(value):
		health = clampi(value, 0, 100)
		health_changed.emit(health)

signal health_changed(value: int)


func _physics_process(delta: float) -> void:
	var direction := Input.get_vector("left", "right", "up", "down")
	if direction == Vector2.ZERO:
		velocity = velocity.move_toward(Vector2.ZERO, speed * delta)
	elif Input.is_action_pressed("run"):
		velocity = direction * speed * 2.0
	else:
		velocity = direction * speed
	move_and_slide()
```

`player.gdb`:

```gdscript
extends CharacterBody2D

/// Pixels per second.
@export var speed := 300.0

var health := 100 {
    set(value) {
        health = clampi(value, 0, 100)
        health_changed.emit(health)
    }
}

signal health_changed(value: int)

func _physics_process(delta: float) -> void {
    var direction := Input.get_vector("left", "right", "up", "down")
    if direction == Vector2.ZERO {
        velocity = velocity.move_toward(Vector2.ZERO, speed * delta)
    } else if Input.is_action_pressed("run") {
        velocity = direction * speed * 2.0
    } else {
        velocity = direction * speed
    }
    move_and_slide()
}
```

## Getting it

Braced GDScript is part of this fork's engine. Stock Godot cannot load `.gdb` files.

- **Release builds.** The editors and export templates attached to the
  [releases](https://github.com/Shane-Gadsby/godotwebgpu/releases) support it. The release also carries the Rider
  plugin (`godot-gdb-rider-<version>.zip`) and the VS Code extension (`godot-gdb-<version>.vsix`); see
  [Braced GDScript Editors](Braced-GDScript-Editors).
- **Building from source.** It is controlled by the `gdscript_braces` SCons option of the GDScript module, which
  defaults to `yes`. Any editor or template built without the option set supports `.gdb`.

  ```bash
  scons platform=linuxbsd target=editor                        # braced GDScript included
  scons platform=linuxbsd target=editor gdscript_braces=no     # standard GDScript only
  ```

  `./build-linux.sh` passes the same `gdscript_braces` value to the editor and every template it builds, and
  `--no-gdscript-braces` builds the standard ones instead. It also builds the Rider plugin and the VS Code `.vsix`
  from the sibling `godot-gdb-rider` and `godot-gdb-vscode` checkouts into `builds/<version>/editor_plugins/`
  (`--skip-editor-plugins` to skip them, `--plugins-only` for just those).

Build the editor and the templates you export with from the same setting. A template built with
`gdscript_braces=no`, or before braced GDScript was merged (tag `gdb-1.0`), cannot load `.gdb` scripts. See
[Braced GDScript Mixing and Exporting](Braced-GDScript-Mixing-and-Exporting).

To check a binary, run `godot --headless --gdscript-braces-version`: it prints the braced syntax version (`1`), or `0`
for a build without braced GDScript.

## First steps

1. **Create a script.** In the Create Script dialog, choose GDScript and give the path a `.gdb` extension. To make
   `.gdb` the default for new scripts, enable **Project Settings > Editor > Script > Braced GDScript By Default**
   (`editor/script/braced_gdscript_by_default`, an advanced setting). Script templates are converted to braces when
   used.
2. **Or convert existing scripts.** In the FileSystem dock, right-click scripts or folders and choose
   **Convert to Braced GDScript (.gdb)**. Scenes, resources and paths in other scripts follow the rename.
   **Convert to GDScript (.gd)** goes back.
3. **Format.** **Edit > Reformat Code** (`Ctrl+Alt+L`) in the script editor, or
   `godot --headless --gdscript-format <path>` from a terminal.

## Pages

| Page | Contents |
| --- | --- |
| [Language](Braced-GDScript-Language) | Every construct, the rule for when `{` opens a block, comments, ternaries, arrow lambdas, what is not supported |
| [Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion) | Reformat Code, `--gdscript-format`, `--gdscript-convert`, the format server, the language server, `.editorconfig` settings |
| [Editors](Braced-GDScript-Editors) | The Godot editor, the Rider plugin, the VS Code extension, the tree-sitter grammar |
| [Mixing and Exporting](Braced-GDScript-Mixing-and-Exporting) | `.gd` and `.gdb` in one project, `.gdbc` in exports, templates, web exports |
| [FAQ](Braced-GDScript-FAQ) | Common questions, and the spellings that were left out on purpose |
| [Internals](Braced-GDScript-Internals) | For contributors: the tokenizer translation, the formatter, upstream merges, tests |

## See also

- [Braced GDScript Language](Braced-GDScript-Language)
- [Braced GDScript Formatting and Conversion](Braced-GDScript-Formatting-and-Conversion)
- [Braced GDScript Editors](Braced-GDScript-Editors)
- [GDScript reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html) (Godot documentation)
