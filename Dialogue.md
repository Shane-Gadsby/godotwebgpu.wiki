A dialogue system built into the engine: conversations written as text in `.talk` files (or built in a node graph), played by a `DialogueRunner`, shown with ready-made HTML and CSS templates, and tested from the editor and the command line.

Official Godot has no dialogue system. This fork adds one as a module (`modules/dialogue`) that is always on, so there is nothing to install and nothing to enable.

## What you get

| Part | What it is | Page |
| --- | --- | --- |
| `.talk` and `.cast` files | The text format: nodes, lines, choices, conditions, commands and cues, written with braces | [Talk Syntax](Dialogue-Talk-Syntax) |
| `DialogueResource` | A `.talk` file loaded as a resource: its text, its tree and an edit API | [Internals](Dialogue-Internals) |
| `DialogueRunner` | A node that plays a conversation one line or set of choices at a time | [Getting Started](Dialogue-Getting-Started) |
| The **Dialogue** main screen | The text and a node graph side by side, problems, a play preview, find | [Graph Editor](Dialogue-Graph-Editor) |
| `DialogueBarks` and `DialogueActor` | One-off lines said because something happened (you walked past, an alarm), with cooldowns, priorities and bubbles | [Actors and Barks](Dialogue-Actors-and-Barks) |
| `DialogueLocalisation` and `DialogueVoiceBank` | Translation files by line ID, voice-over, recording scripts, pickups | [Localisation and Voice](Dialogue-Localisation-and-Voice) |
| `DialogueStaging` and `DialogueLipSync` | Facing, camera shots and a moving mouth, all driven by cues in the file | [Staging and Lip Sync](Dialogue-Staging-and-Lip-Sync) |
| `DialogueFuzzer`, `DialogueDiff`, `--dialogue-check` | Playing a conversation many times, coverage, choice analytics, a story-level diff | [Testing Tools](Dialogue-Testing-Tools) |
| `DialogueImporter` | Dialogic, Yarn Spinner, Ink and articy:draft files converted to `.talk` with a report | [Importers](Dialogue-Importers) |
| Six UI templates | A classic box, speech bubbles, a visual novel, a choice wheel, subtitles and a chat log, in HTML and CSS | [UI Templates](Dialogue-UI-Templates) |

## A conversation in one look

```text
// res://dialogue/marra.talk
speaker marra "Marra" color:#e6b450

node start {
    marra (tired): The lantern is failing.  #id:mar-0001
    marra (hopeful): Will you carry it?  #id:mar-0002
    - I will.  #id:mar-0003 {
        set Quest.lantern = "carried"
        marra: Then take it, and mind the wick.  #id:mar-0004
        -> END
    }
    - I can buy oil.  [if Player.coins >= 3] [locked "Costs 3 coins"]  #id:mar-0005 {
        set Player.coins -= 3
        -> start
    }
}
```

```gdscript
var runner := DialogueRunner.new()
add_child(runner)
runner.line_started.connect(func(line): print(line["speaker_name"], ": ", line["plain"]))
runner.start(preload("res://dialogue/marra.talk"), "start", {"Quest": {"lantern": ""}, "Player": {"coins": 5}})
runner.advance()
```

The runner stops at each line until the game calls `advance()`, and at each set of choices until it calls `choose(index)`. Everything between is done for it: `set`, `do`, `cue`, `if`, jumps and calls.

## How it works

1. **The text is the truth.** A `.talk` file is plain text. Anything that makes dialogue without typing (the graph, a tool, an importer, a script) goes through the `DialogueResource` edit methods and is written back out as text. Reading that text gives the same tree, byte for byte, comments and layout included.
2. **The editor shows the file twice.** The Dialogue screen has the text and a node graph. They are one file: a graph edit is written into the text by patch, a typed edit is parsed after a short rest and the graph follows. A conversation can be written entirely as text, or built entirely in the graph, and each reads the other.
3. **A conversation reads the game through names.** `Quest.lantern` is the object `Quest` in the context you pass to `start()` (an Object, a Dictionary, or an array of them) or an autoload. Conditions and commands are Godot `Expression`s, so anything an `Expression` can reach, a file can read.
4. **`cue` is how a file talks to the game.** `cue camera close_up marra` becomes a `cue` signal with a name and arguments. The game decides what it means, or adds a `DialogueStaging` node that answers the common ones.
5. **Every line and choice has an ID**, `#id:mar-0001`. Translations, voice-over, recording scripts, analytics and the story diff all key on it, and an ID never changes when the text is edited or the line is moved.
6. **Nothing throws.** A mistake in a file never fails loading. `get_problems()` lists it with a line and column, and a runner reports errors through `error_raised` and carries on where it can.

## Where the pieces run

| | Editor | Game |
| --- | --- | --- |
| Reading and playing `.talk` files, barks, staging, lip sync, the six templates | yes | yes, native and web |
| The **Dialogue** main screen (text, graph, preview, Review and Translate menus) | yes | no |
| `--dialogue-check`, `--dialogue-diff` and `--dialogue-import` | yes (editor builds) | no |

The command line tools and the Dialogue screen are part of editor builds. A game, including a web export, has the runner and everything that plays a conversation: it needs no network and no files beyond the resources it loads.

## Project settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `dialogue/voice/folder` | `res://dialogue/voice` | Where `DialogueVoiceBank` looks for recordings, in a folder per locale |
| `dialogue/analytics/variables` | empty | The variable names a runner's `choice_analytics` event may carry |

## Where to go next

- New here: [Getting Started](Dialogue-Getting-Started) takes a first conversation from a `.talk` file to the screen.
- Writing conversations: [Talk Syntax](Dialogue-Talk-Syntax) lists every construct, with an example for each.
- Class reference: the editor's help (`DialogueRunner`, `DialogueResource`, `DialogueBarks`, `DialogueActor`, `DialogueVoiceBank`, `DialogueLocalisation`, `DialogueStaging`, `DialogueLipSync`, `DialogueLipSyncTrack`, `DialogueFuzzer`, `DialogueDiff`, `DialogueImporter`) and the [documentation site](https://apps.gakkle.com/godot-docs/).

## See also

- [Dialogue Getting Started](Dialogue-Getting-Started)
- [Dialogue Talk Syntax](Dialogue-Talk-Syntax)
- [Dialogue Graph Editor](Dialogue-Graph-Editor)
- [Dialogue Internals](Dialogue-Internals)
- [HTML and CSS UI](HTML-CSS-UI)
