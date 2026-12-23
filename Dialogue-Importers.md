Bring a conversation in from another tool and keep working in `.talk`. `DialogueImporter` reads **Dialogic** (`.dtl`, Dialogic 2), **Yarn Spinner** (`.yarn`), **Ink** (source `.ink`) and **articy:draft** (JSON export) files and writes `.talk` through the edit API, so what it writes is exactly what the writer writes.

**The report is the point.** An importer never drops something quietly. Each one returns a list of items saying what it was and what became of it, and what a person should do. **Read the warnings before you play the result.**

## Three ways in

| Way | How |
| --- | --- |
| The editor | The Dialogue screen's **Node > Import dialogue...** (or the button on its start page). Each chosen file becomes `res://dialogue/<name>.talk`, nothing is overwritten (a second import of the same name becomes `<name>_2.talk`), and the report opens in a window |
| The command line | `godot --headless --dialogue-import <format> <in> [out]` |
| Code | `DialogueImporter.convert()` and `convert_file()` |

The formats are named `dialogic`, `yarn`, `ink` and `articy`. `DialogueImporter.get_formats()` lists them and `get_format_for_path(path)` tells the format from the extension.

## An import, start to finish

A small Yarn script:

```text
title: Start
---
Marra: The lantern is failing. #line:mar-0001
Marra: Will you carry it?
-> I will.
    <<set $coins -= 1>>
    <<jump Done>>
-> I can buy oil. <<if $coins >= 3>>
    Marra: Good.
-> Not today.
    <<stop>>
===
title: Done
---
<<declare $coins = 3>>
Marra: Thank you.
<<fade_out 2>>
===
```

Convert it:

```bash
godot --headless --path . --dialogue-import yarn story.yarn res://dialogue/story.talk --all
```

```text
wrote res://dialogue/story.talk
story.yarn:15: info: `<<declare $coins = 3>>` has no equivalent: the file does not declare variables. What to do: Set the variable's starting value in the game (the context passed to DialogueRunner.start), or `set` it at the top of the first node. [yarn.declare]
story.yarn:17: info: The command `<<fade_out>>` became `cue fade_out`. What to do: The game needs a handler for the cue `fade_out` (DialogueRunner.cue). [yarn.command]
0 error(s), 0 warning(s), 2 note(s).
```

and what it wrote:

```text
speaker marra "Marra"
node Start {
    marra: The lantern is failing.  #id:mar-0001
    marra: Will you carry it?  #id:mar-0002
    - I will.  #id:mar-0003 {
        set coins -= 1
        -> Done
    }
    - I can buy oil.  [if coins >= 3]  #id:mar-0004 {
        marra: Good.  #id:mar-0005
    }
    - Not today.  #id:mar-0006 {
        -> END
    }
}

node Done {
    marra: Thank you.  #id:mar-0007
    cue fade_out 2
}

//@next-id 7
```

The Yarn line ID `#line:mar-0001` became `#id:mar-0001`, the lines without one got new IDs, `$coins` became `coins`, and the unknown command became a `cue` the game needs to answer. Now run the checker over the result, and play it.

| Flag | Effect |
| --- | --- |
| `--all` | Show the notes too (information) |
| `--json` | Print the report as JSON |
| `--strict` | Fail the run on a warning |
| `--no-ids` | Leave lines without an ID |
| `--id-prefix abc` | The prefix for new IDs |
| `--option key=value` | Set an option, such as `variable_scope=Vars` |

A folder as `<in>` converts every file of the format in it, into the folder `<out>`.

## From code

```gdscript
var result := DialogueImporter.convert("yarn", FileAccess.get_file_as_string("res://story.yarn"))
print(DialogueImporter.format_report(result.report, false))   # what to look at
if result.ok:
	var f := FileAccess.open("res://dialogue/story.talk", FileAccess.WRITE)
	f.store_string(result.source)
```

`convert(format, source, options)` returns a Dictionary with `ok`, `source` (the `.talk` text), `resource` (a `DialogueResource` of it), `report` and the counts. `convert_file(format, path, out_path, options)` reads and writes files. `format_report(report, with_info)` writes the report as text.

## The report

Each item of a report is a Dictionary `{file, line, severity, code, what, todo}`:

| Key | Meaning |
| --- | --- |
| `line` | The line of the **source** (0 when the source has none, as in articy's JSON) |
| `severity` | `error`: the result is not a valid file (nothing is written). `warning`: the meaning may differ or the game must provide something. `info`: a note |
| `what` | What it was and what became of it |
| `todo` | What a person should do |

What has no equivalent is kept as a comment or a `cue` where that keeps the information. After converting, the importer writes the result, reads it back and runs the checker over it: an expression that does not parse, or a jump to a node that is not there, becomes an item at the source line it came from. So does a line whose last words the reader would take for a tag (`#word`) or a modifier.

## What is kept, and how

- **Line IDs.** A Yarn `#line:abc` and a Dialogic `#id:abc` become `#id:abc`. An articy object's ID is its line's ID (`#id:0x0100000000000A6E`; a choice's menu text is `<id>_menu`). Lines without one get IDs as `assign_line_ids()` makes them, unless `assign_ids` is `false`. An ID the source uses twice is kept once and reported.
- **Variables and conditions** are Godot Expressions. Dialogic `{coins} > 2` becomes `coins > 2`. Yarn `$coins` becomes `coins`, `visited("N")` is `(seen("N") > 0)`, `random()` is `randf()`, `dice(6)` is `randi_range(1, 6)`. An Ink knot's name in an expression is `seen("knot")`, and `RANDOM(a, b)` is `randi_range(a, b)`. articy's script `Quest.coins -= 3;` is `set Quest.coins -= 3`.
- **Starting values.** A name is a conversation local first, then the context or an autoload, so **declare the starting values in the game**. The report lists them: Yarn `<<declare>>`, Ink `VAR`, articy's `GlobalVariables`. The option `variable_scope=Vars` puts every variable in an object, `Vars.coins`.
- **Speakers** become `speaker` lines. A Dialogic character's `.dch` file beside the timeline gives the name and colour. Text with no speaker is the narrator (`speaker narrator`, option `narrator`).

## Per format

### Dialogic

| In Dialogic | In `.talk` |
| --- | --- |
| `label` | A node (events before the first label are `start`) |
| `jump label`, `jump timeline/label` | `-> label`, `-> timeline:label` |
| `if` / `elif` / `else` | `if` / `else if` / `else` |
| `- choice` with `\| [if cond] [else="disable" alt_text="..."]` | A choice with `[if]`, shown locked with the reason |
| `set`, `[end_timeline]` | `set`, `-> END` |
| `[pause=1.5]` (seconds) | `[pause=1500]` |
| everything else (`[signal]`, `[wait]`, `[background]`, `[music]`, `join`, `leave`, `[voice]`...) | A `cue` for the game's handler, reported. `[call_node]` and `[voice]` are warnings: write `do Autoload.f()`, and name recordings after line IDs |

A label falls into the next one in Dialogic, so a node that does not end in a jump ends with one to the next (option `fall_through`).

### Yarn Spinner

Nodes by `title:` (a `.` becomes `_`). `position:` is the node's graph position, `when:` is the node's `when`, other headers become comments. `-> option` is a choice with the indented lines as its body. `<<if $x>>` at the end of a line or option is `[if x]`, and `<<once>>` on an option is `[once]`. `<<jump>>`, `<<detour>>` (`call`), `<<stop>>` and `<<set $x to ...>>` convert. Any other `<<command args>>` is `cue command args`. Not converted, and reported: `<<once>>` blocks, `<<enum>>`, `<<jump {$x}>>`, `[select]` and `[plural]` markup, `<<declare>>`.

### Ink

Top-level text is `start` (with `VAR` and `CONST` as `set` lines at its top). A knot is a node, a stitch is `knot_stitch`, a labelled gather at the top of a knot is `knot_label`. `*` is `[once]`, `+` is sticky. `* text [only the choice] after` is a choice whose body starts with `player: text after` (option `player`). `{cond}` before a choice is `[if]`, `* ->` is `[fallback]`, `**` is a choice inside the body. `-> k ->` is `call`, and `-> END` and `-> DONE` are `-> END`. `{c: a | b}` as a line is an `if`, and `{ c: ... - else: ... }` forms are `if` / `else if` / `else`. `Name: text` is spoken by `name` (option `speaker_lines`). The Ink **source** is read, not the compiled `.json`. Not converted, and reported: functions, `LIST`, threads `<-`, knot parameters, `INCLUDE` (convert each file), sequences `{a|b|c}`, conditions inside a line (read as the first text) and labels on choices.

### articy:draft

From `Packages[].Models[]` in articy's JSON export. Entities are speakers, a dialogue or flow fragment is a node, a dialogue fragment is a line (its `MenuText` makes it a choice whose body is its `Text`), a hub is a way out with several branches, a condition is an `if` (or the `[if]` of an option), an instruction is `set` or `do`, and a jump is `-> node`. A merge (an object more than one connection leads to) or an object a jump names becomes a node of its own, so the graph is cut at the places it cannot be written as a tree. Stage directions become comments. This follows articy's documented export: try it on a real export of your project and read the report.

## Traps

- The importers convert *syntax*; they do not know your game. `cue` names are the source's (`background`, `join`...), so the game needs handlers for them.
- `seen("node")` counts visits to a node, as Yarn's `visited` and Ink's read counts do, but only inside one runner.
- A converted file is a starting point: run `--dialogue-check` over it, then play it and look at the graph.

## See also

- [Talk Syntax](Dialogue-Talk-Syntax)
- [Testing Tools](Dialogue-Testing-Tools)
- [Dialogue](Dialogue)
